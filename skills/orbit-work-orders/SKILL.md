---
name: orbit-work-orders
description: >-
  Turn an Orbit Blueprint requirement or slice into one or more highly
  specific, agent-agnostic work orders that a coding agent (Claude Code,
  Cursor, etc.) can execute end-to-end. Use this whenever the user wants to
  decompose, break down, or "create work orders" from a blueprint, slice, or
  requirement (e.g. REQ-ALLOC-008) — including phrases like "write work
  orders", "break this requirement into tasks for a coding agent", "decompose
  this slice", "make WOs for this", "turn this blueprint into buildable
  tickets", or "spec tasks for the dev agent". This is the companion to the
  orbit-blueprint skill: the blueprint defines *what* to build, the work
  orders define the *executable units* that get it built. Trigger even if the
  user doesn't say "work order" but is clearly asking to convert a blueprint
  requirement into coding tasks.
---

# Orbit Work Orders

## What this produces

A set of **work orders** decomposed from a single Orbit Blueprint requirement
or slice. A work order is the unit a coding agent picks up and finishes in one
focused effort — small enough to be unambiguous, complete enough to ship
something real. They're written into the project's `.orbit/` folder — one file
per work order, under its slice, each with a globally unique ID — so they sit in
order next to the blueprint and can be dropped into the Planner.

The defining quality of a good work order is that a competent coding agent,
**given only the work order plus access to the repo, could implement it
correctly without asking a human anything.** Everything that would otherwise
require a clarifying question must be in the work order: the intent, the
constraints, the files, the rules, and how to know it's done.

Two phases: **read and decompose** the source requirement, then **write** the
work orders.

## Phase 1 — Read the blueprint requirement, then decompose

Start from the Orbit Blueprint. The user will point you at a requirement, a
slice, or a blueprint file. Read it fully — the slice's *Done looks like*,
*Steps*, *Relevant files*, and *Dependencies* are your raw material, and the
blueprint header (data model, roles, stack) is the context you'll carry into
each work order. If the source is ambiguous or you can't find it, ask the user
which slice/requirement to convert rather than guessing.

**If you're in an existing repo, verify against the real code before writing the
scope — don't trust the blueprint's data model on faith.** A work order's whole
value is that it names the *real* files, models, and fields the agent will edit.
Read the actual schema (`schema.prisma`, Drizzle `schema.ts`, `models.py`,
migrations…) and grep for the models a work order will touch, so its Scope edits
the existing `Attachment`/`Document`/etc. instead of creating a duplicate, and
any schema change is expressed against the current shape. The blueprint should
already be grounded, but the work order is the last line of defense before code
gets written — `references/codebase-grounding.md` has the procedure. When a work
order changes the schema, name the existing model and say exactly what's added
or altered.

Then **decompose into several work orders.** A single requirement usually
becomes 2–6 work orders. Decompose along seams that let each piece be built and
verified independently:

- **By layer-bundle, kept vertical.** Prefer "schema + endpoint + the UI that
  uses it" over "all schema" then "all UI". Each work order should leave the
  app in a working, demoable state.
- **By surface.** A list view, a create/edit form, and a detail page are often
  three natural work orders even within one feature.
- **By independently testable behavior.** If two behaviors can be verified
  separately and don't have to ship together, they can be separate work orders.

Right-size each one: roughly a few hours to ~a day of agent work. If a work
order's acceptance criteria sprawl across unrelated behaviors, split it. If
several work orders can't be verified on their own, merge them. Then **order
them by dependency** and record those links — this is what lets the Planner
sequence and parallelize them.

**Distribute the slice's points across its work orders.** The slice carries a
committed Orbit-point estimate from the blueprint (see
`references/estimation-rubric.md`). Give each work order a single point number
reflecting its share of the effort, and **make the work orders sum exactly to
the slice's points** — no more, no less. If your bottom-up sense of the work
orders adds up to more than the slice estimate, that's a real signal: either the
slice was under-estimated (flag it) or a work order is heavier than it looked.
Keep the arithmetic honest; the budget tracking downstream depends on it.

Briefly show the user the proposed decomposition (the list of work-order titles
with their dependency order) and let them adjust before you write all the
detail. The split is the highest-leverage decision; cheap to correct now.

## Work-order IDs are unique within the plan — read the plan's registry first

Work orders live inside this plan's folder under `.orbit/<plan-slug>/` (see
`references/orbit-workspace.md` — `.orbit/` holds one folder per project/feature,
and paths like `.orbit/index.md` below mean *within the current plan folder*).
Their IDs are unique across the **whole plan**, not per slice or per
decomposition: `WO-014` names exactly one piece of work in this plan, forever.
Two work orders must never share an ID, even from different slices or runs.

So before assigning IDs: **read this plan's `index.md`, take the `Next work-order
ID` (or the highest ID issued), and number this batch continuing from there** —
monotonic, zero-padded (`WO-007`, `WO-008`…). Never restart at `WO-001` for a
new slice, and never reuse a cancelled work order's number. After writing, bump
`Next work-order ID` in the index. If this plan folder doesn't exist yet, start
its sequence at `WO-001` and create the folder as you go. (A different plan
folder is a separate effort with its own sequence — that's fine.)

**The invariant: within the plan, one ID → exactly one work order, forever.**
Before you finalize a batch, verify it — scan the existing IDs in `index.md` and
the plan's `slices/**/WO-*.md` filenames and confirm none of your new IDs already
exists anywhere, in any slice. If you ever find the same ID on two work orders,
that's a defect to fix immediately: keep the original holder, reassign the
duplicate a fresh next-in-sequence ID, and update every `Depends on` / `Unblocks`
reference that pointed at it. Treat an ID like a permanent serial number, not a
position in a list.

## Orbit stack context

Work orders must name real files, paths, and conventions so the agent isn't
guessing where code goes. The Orbit defaults and conventional paths are in
`references/orbit-stack.md` — read it before writing so the *Scope* and *Test*
sections reference real targets (a Next.js App Router app: `app/`,
`app/api/<resource>/route.ts`, `lib/db/schema.ts`; or a separate Node.js /
Python service when split out). The blueprint names the chosen auth provider
(WorkOS / Clerk / BetterAuth), database (PostgreSQL by default), storage (R2),
and deploy target (Render) — inherit those choices. If the blueprint declared a
different stack for any layer, use that instead.

## Phase 2 — Write each work order

Read `references/work-order-template.md` for the exact skeleton and a worked
example before writing. Each work order uses this structure:

```
## WO-<NN> — <Imperative title>

- Requirement: <REQ-id / blueprint slice it implements>
- Phase: <N>
- Points: <n>   (its share of the slice's estimate; WOs sum to the slice)
- Branch: wo/<WO-id>-<slug> → slice/<NN>-<slug>   (feature branch → slice umbrella)
- Assignee: <name or "Unassigned">
- Depends on: <WO ids, or "None">
- Unblocks: <WO ids, or "—">

### Context & reasoning
<Why this exists and what the agent must understand before coding.>

### Scope — what's included
<The concrete build, with real files/paths. Plus what's explicitly NOT in scope.>

### Acceptance criteria
- [ ] <observable, testable conditions>

### Validation & Definition of Done
<The tests to build and run, plus the completion gate and when to escalate.>
```

What each section is for — and why it matters:

**Context & reasoning.** This is the section that separates a work order from a
checklist. A coding agent with good context makes good judgment calls on the
hundred things you didn't spell out; without it, it implements the literal
words and gets the shape wrong. Give it: the user-facing goal this serves,
where it sits in the product and data model, the key design decisions and
constraints, and any non-obvious rules it must honor (snapshot-vs-live
semantics, server-side visibility rules, soft-delete/audit expectations). Write
it as orientation for a smart colleague who just joined, not as ceremony.
**Carry down the costly-to-change decisions the blueprint already made** — the
architecture/topology, the schema shape (indexing, multi-tenancy isolation,
enums/constraints), the chosen auth provider, and the cost guardrails that apply
to this piece (pagination, no-N+1, connection pooling, idempotent jobs). The
agent shouldn't re-derive or contradict those — the work order is where the
blueprint's decisions become concrete instructions.

**Scope — what's included.** The concrete deliverables: components, endpoints,
schema changes, behaviors — named against real files where known. Equally
important, state what's **out of scope** for this work order so the agent
doesn't gold-plate or wander into the next work order's territory.

**Acceptance criteria.** Observable, testable conditions, ideally as a
checklist. Each should be something you could demonstrate. "Deactivating a
service removes it from the case-open dropdown" beats "service management
works." These are the contract for "done."

**Validation & Definition of Done.** This is the completion contract — the work
order isn't done when the code is written, it's done when tests prove it works.
Spell out, for this specific work order: the unit + integration tests that cover
each acceptance criterion, the one Playwright E2E on its critical user journey
(when it has a UI flow), the smoke check, and the green-suite + clean-migration
gate. Keep it agent-agnostic but concrete enough to actually run. Crucially,
state **when the agent should stop and ask the human** instead of marking it
done — when tests won't pass after an honest attempt, when a needed
secret/access is missing, or before a destructive/irreversible action — so the
agent escalates rather than faking a pass. The full standard (what to build,
the DoD checklist, the escalation rules) lives in
`references/validation-protocol.md`; read it and tailor the section to this work
order rather than restating it generically.

**Dependencies & sequencing.** *Depends on* lists the work orders that must be
merged first; *Unblocks* names what this one frees up. Accurate links are what
make the set schedulable rather than a flat pile.

## Where work orders live — inside the plan folder

Work orders go inside this plan's folder, `.orbit/<plan-slug>/`, alongside the
slice they implement, so the plan stays in one navigable place. Read the plan's
`index.md`/`blueprint.md` first to confirm which folder you're working in (see
`references/orbit-workspace.md`). Concretely:
- Save each work order as its own file under its slice:
  `.orbit/<plan-slug>/slices/<NN>-<slug>/WO-<id>-<slug>.md`, using the plan's
  IDs from the registry.
- Update the plan's `index.md`: list the new work orders under their slice
  (status `planned`), set each slice's roll-up status, and bump `Next work-order
  ID`.
- The blueprint and slices already live in this plan folder; read them from
  there and keep your names consistent with `blueprint.md` and `slice.md`.

These are living reference files — when a coding agent later finishes or gets
blocked on a work order, update its status in `index.md` so the next agent knows
the state. After writing, present the new work-order files (and the updated
index) to the user; offer a single combined markdown export if they want one for
pasting into the Planner.

Once the work orders exist, the **orbit-execute** skill is the runtime companion
that builds one end-to-end — grounding, planning, building on its branch,
proving it with the validation gate, and converging through review. This skill
defines the *what*; orbit-execute drives the *build*.

## Branching — a branch per work order under a slice umbrella

Each work order maps to a git branch so the plan and the code line up by id. The
model (full details + commands in `references/branching.md`):

- **One umbrella branch per slice**, `slice/<NN>-<slug>`, branched from `main` —
  the integration branch for the whole slice.
- **One feature branch per work order**, `wo/<WO-id>-<slug>`, branched from the
  slice umbrella. The WO id lives in the branch name on purpose, so every branch,
  PR, and commit traces to exactly one work order. Record it in the WO's
  **Branch** field, and name the umbrella in the slice summary.
- **Flow: work order → slice umbrella → main.** A work order PRs into its slice
  umbrella once its Validation & Definition of Done passes; the umbrella merges to
  `main` when the whole slice is done and green.
- **Propose worktrees when a slice has parallel work orders.** If the work orders
  in a slice are independent (their `Depends on` lists don't chain them), offer
  the user `git worktree` so they can be built in parallel in separate dirs — but
  only set it up if they say yes; otherwise the same branches work sequentially.

## Change orders — record every scope change

Once a slice and its work orders exist, scope shouldn't change silently. When
something is added to, removed from, or modified in scope, create a **change
order** — the auditable record of what changed, why, and the evidence it
happened — so later slices and work orders inherit that context instead of
tripping over an unexplained delta. `references/change-orders.md` is the full
procedure and template; the essentials:

- **Raise one when scope actually shifts**, from either direction: the user
  asks to add/remove/change something after the relevant work exists, *or* the
  agent discovers something mid-work (a schema conflict found during grounding,
  a false blueprint assumption, a blocked work order that changes the plan).
  Don't quietly work around a discovered conflict — record it. Trivial wording
  fixes don't need one.
- **Its own ID sequence.** Change orders are `CO-001`, `CO-002`… — a separate
  monotonic line tracked by `Next change-order ID` in `.orbit/index.md`, never
  mixed with `WO-###` and never reused.
- **It captures type (ADD / REMOVE / CHANGE), the trigger & evidence, the exact
  change, the impact, and a carry-forward note** — the durable consequence
  future slices must honor (a deferral, a binding schema decision, something
  cut).
- **Every change order carries a point delta and a billable/absorbed flag**, and
  updates the budget — this is how we never quietly eat cost. See the next
  section.
- **Apply it, don't just describe it:** write the CO under
  `.orbit/change-orders/`, then edit the blueprint/slice and create, modify, or
  cancel the affected work orders. **Removal is a cancellation, not a deletion**
  — mark the work order `cancelled` and link the CO so the evidence survives.
  Update the index (bump `Next change-order ID`, add a change-log row).
- **Read them as context.** When grounding or decomposing later work, read
  `.orbit/change-orders/` first — the carry-forward notes are binding.

## Budget & point drift — never quietly eat cost

The blueprint set a committed point **baseline** for the project (1 point = $100
internally). Scope changes move the real number, and the whole point of tracking
it is so we notice *before* the agency silently absorbs the cost. The model lives
in `references/estimation-rubric.md`; the operational rules:

- **Every change order has a point delta** (`+6`, `−4`…) and a flag:
  **billable** (the client agreed to pay) or **absorbed** (we eat it).
- The `.orbit/index.md` Budget block tracks three numbers in points:
  **Baseline** (original total), **Contracted** (baseline + billable deltas),
  and **Allocated** — the current best total of real work, counted per slice as
  its **work-order points once decomposed, else its slice estimate**, then
  adjusted by change-order deltas. Defined this way, Allocated = Baseline at the
  start (Drift 0), and decomposing a slice doesn't move it (WOs sum to the slice)
  — only a change order or a deliberate re-estimate does. **Drift = Allocated −
  Contracted.**
  - A *billable* change raises Contracted and Allocated together → no drift.
  - An *absorbed* change raises Allocated only → positive drift = internal cost.
- **Warn on any net overage.** The moment a change pushes Drift above zero, tell
  the user plainly — e.g. "This adds 6 points; we're now +6 over the contracted
  budget (~$600 internal cost). Pass it to the client (mark it billable) or
  absorb it?" — and let them decide. Don't bury it; surfacing drift early is the
  feature.
- Whatever they decide, the change order records the delta and the flag, and the
  index Budget block is updated. This is also the post-mortem trail: when a
  project ends over baseline, the change orders show exactly where the points
  went and which were under-estimates vs. genuine additions.

When new work orders come from a change order, they carry their own points like
any work order, and those points are part of Allocated.

## Quality bar

- **The no-questions test.** Reread each work order as if you were the coding
  agent with only the repo. If you'd have to ask a human something to proceed,
  that answer belongs in the work order — usually in Context or Scope.
- **Vertical and shippable.** Each work order should leave the app working.
  Avoid horizontal slabs ("write every migration") that produce nothing
  demoable on their own.
- **Specific over exhaustive.** Reference real files and the precise behavior;
  don't pad with generic engineering boilerplate the agent already knows.
- **Honest dependencies.** Don't serialize work that could run in parallel, and
  don't claim independence that isn't real — both mislead the Planner.
- **Provable, not just plausible.** Every work order ends with a runnable
  validation gate and an explicit escalation rule, so the executing agent proves
  the work and asks for help when blocked instead of declaring false success.
- **Real, not assumed.** In an existing repo, the model and field names in a
  work order are the ones actually in the schema — verified, not inferred from
  the blueprint. A work order that tells the agent to create a model that
  already exists is a defect.
