# The execution workspace — `.orbit/<plan-slug>/execution/WO-<id>/`

Executing a work order is **stateful, resumable work**, not a single pass. A run
can span context windows, get interrupted, or be picked up by a different agent
the next day. So every execution writes its progress into a durable working
directory that any agent can resume from — the planning artifacts (`blueprint.md`,
`slices/`, `index.md`) say *what* to build; the execution dir records *how far
the build has got*.

## Layout

Each work order under execution gets its own folder inside the plan, separate
from the `slices/` planning tree so runtime state never muddies the plan:

```
.orbit/<plan-slug>/
  execution/
    WO-007/
      context.md              # the distilled brief: WO + carried-down decisions, grounded
      implementation-plan.md  # the plan: files, signatures, control flow, ordered steps
      checklist.md            # the certification-gated progress checklist (the source of truth for "where am I")
      review-log.md           # the multi-round Blocking/Advisory review record
    WO-008/
      ...
```

`<plan-slug>` and the work-order IDs come from the plan's `index.md` registry
(see `orbit-workspace.md`) — `WO-007` here is the exact same work order as
`slices/<NN>-<slug>/WO-007-<slug>.md`. The four files are the templates in this
folder's siblings: `context-template.md`-shaped brief, `implementation-plan-template.md`,
`checklist-template.md`, `review-log-template.md`.

## Resume semantics — the core rule

**Before initializing anything, check whether `.orbit/<plan-slug>/execution/WO-<id>/`
already exists.**

- **If it exists, resume from it.** Read `checklist.md` first — it is the source
  of truth for where the build stopped. Read `context.md` and
  `implementation-plan.md` for the brief and plan, and `review-log.md` for any
  review rounds already done. Pick up at the first unchecked checklist item.
  **Never re-initialize or overwrite an existing execution dir** — you'd destroy
  the record of what's already done.
- **If it does not exist, initialize it** — create the folder and the four files
  from the templates, filling `context.md` and `implementation-plan.md` before
  writing any code (see the skill's phases). Initialization is the *only* time
  these files are created; after that they're updated in place.

This mirrors the rest of Orbit: the artifacts are living files an agent maintains,
not write-once outputs. The init is deliberately destructive-averse — if a folder
is there, something already happened, and the safe move is to read it, not clobber
it.

## What each file is for

- **`context.md`** — the self-contained brief. A copy of the work order's intent,
  scope, and acceptance criteria, plus the costly-to-change decisions carried down
  from the blueprint (architecture, schema shape, auth provider, cost guardrails)
  and the **grounded** facts confirmed by reading the real code (the actual model
  and field names this WO touches). This is what lets the build proceed without
  re-reading the whole plan each time.
- **`implementation-plan.md`** — the plan written *before* the bodies: the files
  to be touched grouped by area, the signatures/interfaces defined up front, the
  control flow, and the steps in build order with parallelizable ones flagged.
  See `implementation-plan-template.md`.
- **`checklist.md`** — the certification-gated checklist: the ordered phases of
  the build, each box ending `[x]` or `[SKIP]` (never bare `[ ]` at completion),
  each phase closing with a single **Certification** line that must be checked to
  advance. See `checklist-template.md`. This is the file you read first on resume.
- **`review-log.md`** — the review record: one section per round, each finding
  tagged **Blocking** or **Advisory**, each round ending in **APPROVED** or
  **CHANGES REQUESTED**. Completion requires a round that converges to zero
  blocking findings. See `review-log-template.md`.

## Cleanup

The execution dir is part of the plan's audit trail — it shows how the work order
was actually built and verified, which is useful in a post-mortem. Keep it by
default. Only remove it on the user's explicit request (e.g. they want the plan
folder tidied after a slice ships); never delete it automatically as part of
"finishing".

## Relationship to git

The execution dir tracks *state*; git tracks *code*. They line up through the
work-order ID: the build happens on `wo/<WO-id>-<slug>` (see `branching.md`), and
`.orbit/<plan-slug>/execution/WO-<id>/` records its progress. Commit the execution
artifacts alongside the code on the WO branch so the state travels with the work.
