---
name: orbit-execute
description: >-
  Execute a single Orbit work order end-to-end — ground in the real code, write
  an implementation plan, build it on its own branch, prove it with tests, run
  multi-round review until it converges, and close it out in the .orbit plan.
  Use this whenever the user wants to build, implement, run, or "do" a work order
  or the next work order from an Orbit plan — including phrases like "execute
  WO-007", "build the next work order", "implement this work order", "start the
  next WO", "run the work order", "do WO-012", or "work through this slice's work
  orders". This is the runtime companion to orbit-work-orders: that skill writes
  the work orders, this skill drives a coding agent through building and
  certifying one. Trigger when the user points at a work order (or an .orbit plan)
  and wants it actually built and verified, not just planned. It is resumable —
  if a work order's execution was already started, pick it up where it stopped.
---

# Orbit Execute

## What this produces

A **built, tested, reviewed, and closed-out work order**: real code on the work
order's branch, a passing validation gate, and the plan updated to reflect it.
Along the way it leaves a durable, resumable execution record under
`.orbit/<plan-slug>/execution/WO-<id>/` (brief, implementation plan, certification
checklist, review log) so the build is legible and can be picked up by any agent.

This is the runtime end of the Orbit pipeline. The other skills *plan*:
orbit-blueprint says what to build, orbit-work-orders decomposes it into
executable units. **orbit-execute builds one of those units** — and crucially, it
doesn't stop when the code is written; it stops when the work order is **proven to
work** and converged through review, or when it has honestly escalated a blocker
to the human.

The defining quality: a work order executed this way is one a human can trust
without re-deriving it — every acceptance criterion has a test that passes, the
build matches the blueprint it inherits, and the record shows exactly how it got
there.

## Phase 0 — Locate the work order, then check for a resume

First, find the work order you're executing. The user will name one (`WO-007`),
point at a slice, or say "the next one". Read it from its plan folder —
`.orbit/<plan-slug>/slices/<NN>-<slug>/WO-<id>-<slug>.md` — along with the plan's
`index.md` (for status and the ID registry) and the slice it belongs to. If "the
next work order" is ambiguous, read `index.md` and pick the lowest-ID `planned`
work order whose `Depends on` are all `done`; if still unclear, ask.
`references/orbit-workspace.md` describes the plan layout.

**Then check whether this work order is already under execution.** If
`.orbit/<plan-slug>/execution/WO-<id>/` exists, **resume — do not start over.**
Read its `checklist.md` first (it's the source of truth for where the build
stopped), then `context.md`, `implementation-plan.md`, and `review-log.md`, and
continue from the first unchecked box. If the folder doesn't exist, you're
initializing — proceed to Phase 1. The resume rule and the workspace layout are
in `references/execution-workspace.md`; follow it, and never overwrite an existing
execution dir.

Set up the branch before building: each work order is built on
`wo/<WO-id>-<slug>`, branched from its slice umbrella `slice/<NN>-<slug>` (full
model and commands in `references/branching.md`). Use the **Branch** field already
recorded in the work order.

## Phase 1 — Ground & write the brief (`context.md`)

A work order names the files and rules, but **the code is the source of truth** —
verify against it before building, exactly as the planning skills do. Open the
real schema (`schema.prisma`, Drizzle `schema.ts`, `models.py`, migrations…) and
the modules the work order's *Scope* names, and confirm the actual model and field
names. `references/codebase-grounding.md` has the per-stack procedure. If the work
order tells you to create something that already exists, that's a defect in the
plan — stop and reconcile (it may warrant a change order via orbit-work-orders)
rather than building a duplicate.

Write `context.md`: the work order's intent, scope, and acceptance criteria, plus
the **costly-to-change decisions carried down from the blueprint** (architecture,
schema shape, multi-tenancy isolation, the chosen auth provider, the cost
guardrails) and the grounded facts you just confirmed. This is the self-contained
brief the build runs from. Certify Phase 1 on the checklist once the brief
reflects real code.

## Phase 2 — Plan (`implementation-plan.md`)

Before writing bodies, write the plan. List every file the work order will touch
grouped by area; define the signatures and interfaces up front (routes,
functions, component props, schema fields) before any implementation; map the
control and data flow including the non-obvious rules (snapshot-vs-live,
server-side visibility, soft-delete/audit); and lay out the build steps in order,
flagging which are parallelizable. Pre-decide the test plan — which test proves
which acceptance criterion. The full shape and a worked example are in
`references/implementation-plan-template.md`. Certify Phase 2 when a competent
agent could build from the plan without guessing.

## Phase 3 — Build

Implement the plan, step by step, on the work order's branch. Keep the work
**vertical** so the app stays runnable — schema, then the API that uses it, then
the UI — rather than a horizontal slab. Express any schema change against the
*existing* model named in `context.md`. Follow the conventions already in the
repo; document new env vars; hardcode no secrets. As you complete each step, check
its box on `checklist.md`. Certify Phase 3 when every acceptance criterion has
supporting code.

## Phase 4 — Verify (the Validation & Definition of Done gate)

The work order is not done because it's built — it's done when it's **proven**.
Run the full gate from `references/validation-protocol.md`: unit + integration
tests with one per acceptance criterion, the one critical-path E2E if there's a UI
flow, the existing suite green with no regressions, a clean forward migration if
the schema changed, and a smoke check of the feature running end-to-end. Record
each on the checklist with the `[x]` / `[SKIP]` protocol — **no bare `[ ]` boxes
at completion**, and every `[SKIP]` carries a reason that holds up. If a test
won't pass, a secret is missing, or an action is destructive, **stop and escalate
to the human** rather than faking a pass (see the protocol). Certify Phase 4 when
the work is proven, not merely written.

## Phase 5 — Review until it converges (`review-log.md`)

Verification isn't one snapshot — it's **rounds that converge**. Review the build
along three dimensions — correctness & tests, blueprint & requirement alignment,
conventions & safety — and tag every finding **Blocking** (the WO isn't done until
fixed) or **Advisory** (worth noting, not a gate). Each round ends in a verdict:
**APPROVED** (zero blocking) or **CHANGES REQUESTED**. On changes, fix the
blocking findings and run another round, re-checking all three dimensions.
**Completion requires an APPROVED round.** Capture advisory findings as follow-up
work orders or change orders — don't silently fold them into this build and don't
downgrade a real blocker to close the round. The template and the convergence rule
are in `references/review-log-template.md`.

Running the review with genuine independence is what makes it real. When you can,
**dispatch a fresh subagent to do the review round** against `context.md` and the
acceptance criteria — a reviewer that didn't write the code catches what the
author rationalizes. If you review your own work, review against the brief and the
tests, not against your memory of intent.

## Phase 6 — Close it out

Once a round is APPROVED and the checklist is fully `[x]`/`[SKIP]`:

- **Update the plan's `index.md`:** set this work order's status to `done` (or
  `blocked`, with the reason, if you escalated). Roll the slice's status up. Keep
  the points as they are — execution doesn't change the estimate; only a change
  order does. If the build surfaced a real scope change (a schema conflict, a
  false blueprint assumption), raise a **change order** through the
  orbit-work-orders conventions rather than quietly absorbing it.
- **Open the PR into the slice umbrella**, not into `main` — review and merge
  there; the umbrella merges to `main` when the whole slice is done and green
  (`references/branching.md`).
- **Present** what shipped: the work order, what was built, the tests that prove
  it, the review verdict, and any advisory follow-ups raised. Certify Phase 5 on
  the checklist.

Then, if the user wants to continue, pick up the next eligible work order and
start again at Phase 0.

## Where everything lives

- The work order, slice, blueprint, and `index.md` — in the plan folder
  `.orbit/<plan-slug>/` (`references/orbit-workspace.md`).
- The execution record (brief, plan, checklist, review log) — in
  `.orbit/<plan-slug>/execution/WO-<id>/` (`references/execution-workspace.md`),
  committed alongside the code on the WO branch.
- The code — on `wo/<WO-id>-<slug>` (`references/branching.md`).

They line up one-to-one through the work-order ID.

## Quality bar

- **Resumable, always.** The execution dir is the state. Read `checklist.md`
  first; never re-init over an existing run; leave a blocked WO in a clear state
  with the blocker recorded.
- **Grounded, not assumed.** Build against the real schema and modules, not the
  blueprint's guess. A WO that tells you to create an existing model is a plan
  defect to reconcile, not to obey.
- **Vertical and runnable.** Each work order leaves the app working. Don't build
  a horizontal slab that demos nothing.
- **Proven, not plausible.** Every acceptance criterion has a passing test; the
  suite is green; the feature was smoke-checked. "Looks right" is not done.
- **Converged, not just reviewed.** Completion needs an APPROVED round with zero
  blocking findings — ideally from an independent reviewer.
- **Honest when blocked.** Escalate a failing gate, a missing secret, or a
  destructive action to the human. Never fake a pass, weaken a test, or certify a
  phase that doesn't hold.
