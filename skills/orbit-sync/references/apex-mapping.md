# Apex mapping, the sync ledger, and the push/pull procedure

This is the detail behind the skill: how each Orbit file entity maps to an Apex
record over the Apex MCP server, the ledger that makes sync idempotent, and the
exact order of operations for a safe push and pull.

## The Apex hierarchy

Apex is a strict top-down hierarchy: **Project → Requirements → Blueprints → Work
Orders**, with Work Orders optionally slotted into **Phases** (delivery windows).
Everything belongs to exactly one Project. Apex assigns codes automatically
(`REQ-APEX-001`, `BP-APEX-001`, `WO-APEX-001`); the owner defaults to the token's
user (`whoami`).

## Entity mapping and the tools

| Orbit (files) | Apex record | Create | Update / other |
|---------------|-------------|--------|----------------|
| plan folder `.orbit/<plan-slug>/` | **Project** | `create_project` | `get_project`, `list_projects` |
| `requirements.md` → `REQ-<PREFIX>-NNN` (+ `AC-…`) | **Requirement** | `create_requirement` | `update_requirement`, `get_requirement`, `list_requirements` |
| `blueprint.md` (PRD + slice map) | **Blueprint** | `create_blueprint` (pass `requirementIds` it addresses) | `update_blueprint`, `get_blueprint`, `list_blueprints` |
| a slice `slices/<NN>-<slug>/` | **Phase** (delivery window) | `create_phase` | `list_phases` |
| a work order `WO-<id>` | **Work Order** | `create_work_order` (pass `blueprintId` / `requirementId`, and the slice's phase) | `update_work_order`, `get_work_order`, `list_work_orders` |
| work-order status (`planned`/`in-progress`/`done`/`blocked`/`cancelled`) | Work Order state | — | `transition_work_order`, `report_work_order_progress` |
| a merged PR for a WO | linked PR | `link_pull_request` | `attach_work_order_link`, `list_work_order_links`, `remove_work_order_link` |
| discussion | Comment | `create_comment` | `list_comments`, `resolve_comment`, `delete_comment` |

Each Apex artifact carries a **full Markdown document** as its body — pass the
complete artifact text (the requirement with its acceptance criteria, the work
order's context/scope/acceptance/validation), not a summary. Run `whoami` once up
front to confirm the acting user/org before any write.

### Notes on the slice → Phase choice

A slice is an independently shippable vertical feature; an Apex Phase is a delivery
window that work orders slot into. Mapping slice → Phase keeps the work orders
grouped in Apex exactly as they're grouped in the file plan. The blueprint itself
maps to a single Apex **Blueprint** record (the design doc). If a team would rather
model slices as separate blueprints, that's a valid variant — confirm with the
user, then keep the ledger consistent with whatever was chosen.

## The sync ledger — `.orbit/<plan-slug>/apex-sync.md`

The ledger is the identity map that makes sync idempotent and re-runnable. Without
it, a second push duplicates the whole plan. Shape:

```markdown
# Apex sync ledger — <plan name>

Apex project: <projectId> ("<Project name>") · bound <date>
Last full sync: <date> · synced as <whoami user> / <org>

## Map
| Local | Apex id | Apex code | Last synced | Local hash / status |
|-------|---------|-----------|-------------|---------------------|
| (project) | proj_abc | — | <date> | — |
| REQ-CASE-001 | req_111 | REQ-APEX-007 | <date> | a1b2c3 |
| REQ-CASE-004 | req_114 | REQ-APEX-010 | <date> | d4e5f6 |
| blueprint | bp_55 | BP-APEX-003 | <date> | 7788aa |
| slice 02 | phase_9 | — | <date> | — |
| WO-007 | wo_231 | WO-APEX-031 | <date> | status: in-progress |
```

- The **project line binds this plan to one Apex project.** Never push the plan
  into a different project without the user re-confirming the binding.
- The **`Local hash / status`** column lets you detect what changed since last
  sync: recompute the local entity's content hash (or compare status) and only
  `update_*` the ones that moved.
- **Write back immediately.** The instant `create_*` returns an Apex id, record it
  in the ledger before the next call — so an interrupted push resumes without
  duplicating what already landed.

## Push procedure (local → Apex), top-down

1. `whoami` → confirm user/org. Read the ledger for the bound project id.
2. **Project:** if unbound, `create_project` and write `projectId` to the ledger;
   else reuse it.
3. **Requirements:** for each `REQ-*` — mapped & unchanged → skip; mapped & changed
   → `update_requirement`; unmapped → `create_requirement`, record the id.
4. **Blueprint:** create/update, passing the `requirementIds` it addresses (look
   them up from the ledger so the links use Apex ids).
5. **Phases:** ensure a phase exists per slice (`create_phase`); record ids.
6. **Work orders:** for each `WO-*` — create/update with `blueprintId` /
   `requirementId` from the ledger and the slice's phase; then
   `transition_work_order` to mirror its file status and `link_pull_request` if its
   branch merged. Record/refresh each in the ledger.

Always present the create/update/conflict diff and get a go-ahead **before** step 2
— the first write publishes to a shared system.

## Pull procedure (Apex → local), status only

1. `get_*` / `list_*` the mapped entities.
2. **State & assignment:** if a work order was transitioned or (re)assigned in
   Apex, update `index.md` status and note the assignee in the file plan.
3. **Comments:** `list_comments`; surface unresolved ones to the user. A comment
   that's really a scope change → route to orbit-work-orders as a change order; do
   not edit the blueprint silently.
4. Refresh the ledger's last-synced markers.

Pulling **content** (an Apex-side rewrite of a blueprint/requirement body) is a
conflict, handled below — not a silent overwrite of the file plan.

## Conflict rule

An entity is in conflict when its local content changed **and** its Apex record
changed since the ledger's last-synced marker. Stop and present both versions; let
the user pick per entity. Default authority (apply only after the user confirms on
a real conflict):

- **File plan wins** for plan *structure & content* — requirement text, blueprint
  body, work-order scope.
- **Apex wins** for *tracking* — work-order state, assignment, comments.

Record each resolution (and a fresh hash) in the ledger so the next sync is clean.

## Deletion rule

Mirror the change-orders discipline: scope removed from the file plan is
**cancelled, not deleted**, in Apex — `transition_work_order` to a cancelled state
so the record and its history survive. Never `delete_work_order` /
`delete_requirement` / `delete_blueprint` as part of a sync; only on an explicit,
specific user request for that entity.
