---
name: orbit-sync
description: >-
  Sync a local .orbit/ plan to the Apex control tower over the Apex MCP server —
  publishing the project, requirements, blueprint, slices (as phases), and work
  orders, and reading status back. It keeps an ID-mapping ledger so re-syncing
  updates existing Apex records instead of creating duplicates, and surfaces
  conflicts rather than silently overwriting. Use when the user wants the file
  plan reflected in Apex — including "push this to Apex", "sync the plan", "publish
  to the control tower", "update Apex with the new work orders", "pull status from
  Apex", or "is Apex up to date with the plan". The .orbit/ files remain the
  source of truth for the plan; Apex is where it's tracked, assigned, and
  discussed.
---

# Orbit Sync

## What this produces

A two-way bridge between the **file plan** (`.orbit/<plan-slug>/`) and the **Apex
control tower** (via the Apex MCP server). The `.orbit/` files stay the source of
truth for *the plan's structure and content*; Apex is where that plan is tracked,
assigned to real users, transitioned through states, and commented on. Sync keeps
them aligned without either side clobbering the other.

It is **push-primary**: the normal direction is local → Apex (publish the plan and
its updates to the control tower). It also **pulls status back** — assignments,
work-order state transitions, and comments people made in Apex — so the file plan
and the report (orbit-status) reflect reality. It is **not** a symmetric merge:
when both sides changed the same thing, it stops and asks rather than guessing.

The whole thing is **idempotent** thanks to an ID-mapping ledger (below): syncing
the same plan twice updates the existing Apex records, it never creates a second
copy.

## The entity mapping

The Orbit file model and the Apex hierarchy line up cleanly. This is the default
mapping (`references/apex-mapping.md` has the full detail and the exact MCP tools):

| Orbit (files)                          | Apex (MCP)            | Tool |
|----------------------------------------|------------------------|------|
| plan folder `.orbit/<plan-slug>/`      | **Project**            | `create_project` / `get_project` |
| `requirements.md` → `REQ-<PREFIX>-NNN` | **Requirement**        | `create_requirement` / `update_requirement` |
| `blueprint.md`                         | **Blueprint**          | `create_blueprint` (links `requirementIds`) |
| a slice `slices/<NN>-<slug>/`          | **Phase** (delivery window) | `create_phase` |
| a work order `WO-<id>`                 | **Work Order**         | `create_work_order` (links `blueprintId` / `requirementId`, slots into the slice's phase) |
| work-order status                      | Work Order state       | `transition_work_order` / `report_work_order_progress` |
| a merged PR for a WO                   | linked PR              | `link_pull_request` |

Apex assigns its own codes (`REQ-APEX-001`, `WO-APEX-001`…) on create; those are
*not* the local IDs (`REQ-CASE-004`, `WO-007`). The ledger maps one to the other.

## The ID-mapping ledger — what makes sync idempotent

Identity is the whole problem in a sync. Solve it with a ledger at
`.orbit/<plan-slug>/apex-sync.md` that records, for every local entity, its Apex
counterpart and when it last synced:

- The **Apex project id** this plan is bound to (so you never push it into the
  wrong project).
- A table: local ID (`WO-007`) → Apex id/code (`WO-APEX-031`) → last-synced date →
  last-synced content hash or status.

Before creating anything in Apex, **read this ledger.** If a local entity already
has an Apex id, you `update_*` it; only entities with no mapping are `create_*`d,
and you write the new Apex id back into the ledger immediately. `whoami` confirms
which Apex user/org you're acting as before the first write. The ledger is what
prevents the classic sync disaster — a re-run that duplicates the entire plan.

## Phase 1 — Read both sides and compute the diff

Before mutating anything in Apex:

1. **Read the file plan** — `index.md`, `requirements.md`, `blueprint.md`, the
   slices and work orders (`references/orbit-workspace.md`).
2. **Read the ledger** (`apex-sync.md`) to learn what's already mapped, and the
   bound Apex project id (run `whoami` first).
3. **Read the Apex side** for the mapped entities (`get_project`,
   `list_requirements`, `list_blueprints`, `list_work_orders`, `list_phases`).
4. **Compute a diff** in three buckets and **show it to the user before writing**:
   - **To create** — local entities with no Apex mapping yet.
   - **To update** — mapped entities whose local content changed since last sync.
   - **Conflicts** — entities changed on *both* sides since last sync (see below).

Never start writing to Apex before presenting this plan of changes and getting a
go-ahead. Publishing to a shared control tower is an outward-facing action — the
user confirms it.

## Phase 2 — Push (create / update), in hierarchy order

Apply the diff top-down so links always have a target:

1. **Project** — create if this plan isn't bound to one yet; otherwise reuse the
   ledger's project id.
2. **Requirements** — create/update each `REQ-*`; record Apex ids.
3. **Blueprint** — create/update, linking the `requirementIds` it addresses.
4. **Phases** — create a phase per slice (the delivery window).
5. **Work orders** — create/update each `WO-*`, linking `blueprintId` /
   `requirementId` and slotting it into its slice's phase; set status via
   `transition_work_order` and attach a merged PR via `link_pull_request`.

After each create, **write the new Apex id into the ledger before moving on**, so
an interruption mid-push doesn't strand you into duplicating on the next run.
Carry the document bodies across faithfully — each Apex artifact takes a full
Markdown document, so the work order's context/scope/acceptance/validation goes up
intact, not a summary.

## Phase 3 — Pull status back

Apex is where humans assign, transition, and comment. Pull those so the file plan
stays honest:

- **State & assignment** — if a work order was transitioned or assigned in Apex,
  reflect it in `index.md` (status) and note the assignee.
- **Comments** — surface unresolved Apex comments (`list_comments`) to the user;
  they may be requirements changes that warrant a change order back in the file
  plan (hand that to orbit-work-orders).
- Update the ledger's last-synced markers.

Pulling **content** (someone rewrote a blueprint in Apex) is a conflict, not a
silent overwrite — handle it below.

## Conflicts — surface, don't resolve

When an entity changed on **both** sides since the last sync (local content edited
*and* the Apex record edited), **stop and present the conflict** with both
versions; let the user choose which wins, per entity. Default bias: the file plan
is authoritative for plan *structure and content* (requirements, blueprint text,
work-order scope); Apex is authoritative for *tracking* (status, assignment,
comments). But never auto-apply that on a real content conflict — show it and ask.
Record the resolution in the ledger so the next sync starts clean.

## Safety

- **Confirm before the first write.** Show the create/update/conflict diff and get
  a go-ahead; publishing to Apex is outward-facing and shared.
- **Never delete in Apex implicitly.** A work order removed from the file plan is
  *cancelled*, not deleted (mirror the change-orders rule) — `transition_work_order`
  to a cancelled state, don't `delete_work_order`, so history survives. Only delete
  on an explicit, specific request.
- **One plan ↔ one Apex project.** The ledger binds them; refuse to push a plan
  into a project it isn't bound to without the user re-confirming the binding.

## Quality bar

- **Idempotent, always.** Read the ledger first; update what's mapped, create only
  what isn't, write back new ids immediately. A second sync must change nothing it
  already synced.
- **Files are the plan; Apex is the tracker.** Push structure/content up; pull
  status/assignment/comments down. Don't let a pull silently rewrite the plan.
- **Confirm outward writes.** The change diff is shown and approved before
  anything is created or updated in the shared control tower.
- **Conflicts are surfaced, not guessed.** Both-sides edits stop for a human
  decision, recorded in the ledger.
- **No silent deletes.** Removed scope is cancelled with history intact, never
  hard-deleted, unless the user explicitly asks.
