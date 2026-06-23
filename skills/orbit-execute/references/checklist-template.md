# Checklist template — the certification-gated build record

`checklist.md` is the execution's source of truth for **where the build is**. It
is read first on every resume. The shape is a sequence of **phases**, each a few
concrete boxes, and each phase closes with a single **Certification** line that
must be checked before the next phase begins. You don't advance past a phase
whose certification box is unchecked.

Why the gate: it forces the build to actually finish each stage — ground the
code, plan it, implement it, test it, review it — instead of racing to "it
compiles" and leaving verification for never. The certification line is the
agent committing, on the record, that the phase genuinely holds.

## Box states (the `[SKIP]` protocol)

Every box ends as one of:

- `[x]` — done and true.
- `[SKIP]` — not applicable, **with the reason on the same line** (e.g.
  `[SKIP] no schema change in this work order`).
- `[ ]` — outstanding. A bare `[ ]` blocks the phase certification and blocks
  completion.

The rule: **at completion there are no bare `[ ]` boxes** — each is `[x]` or a
defensible `[SKIP]`. This is what makes the checklist auditable rather than a
to-do list someone abandoned halfway. Never `[SKIP]` to dodge real work; the
reason has to hold up to a reviewer.

## Template

```markdown
# WO-<id> — Execution checklist

Work order: ../slices/<NN>-<slug>/WO-<id>-<slug>.md · Branch: wo/<WO-id>-<slug>
Started <date> · last updated <date>

## Phase 1 — Ground & brief
- [ ] Read the work order, its slice, and the blueprint header it inherits
- [ ] Read the real code this WO touches (schema, the modules named in Scope)
- [ ] Confirmed the actual model/field names — context.md reflects the real schema, not the blueprint's guess
- [ ] Carried down the costly-to-change decisions (architecture, schema shape, auth, cost guardrails) into context.md
- [ ] **Certification: Phase 1 complete** — the brief is grounded in real code

## Phase 2 — Plan
- [ ] implementation-plan.md lists every file to be touched, grouped by area
- [ ] Signatures/interfaces defined before bodies
- [ ] Control flow and data flow mapped through the change
- [ ] Steps ordered for build; parallelizable steps flagged
- [ ] **Certification: Phase 2 complete** — a competent agent could build from this plan

## Phase 3 — Build
- [ ] Implemented each step in the plan
- [ ] Schema change expressed against the existing model (if any)   [SKIP if none]
- [ ] New env vars documented; no secrets hardcoded
- [ ] Code follows the conventions already in the repo
- [ ] **Certification: Phase 3 complete** — every acceptance criterion has supporting code

## Phase 4 — Verify (the Validation & Definition of Done gate)
- [ ] Unit + integration tests written, one per acceptance criterion
- [ ] Critical-path E2E passes   [SKIP if no UI flow — say so]
- [ ] Full suite green — no regressions
- [ ] Migration applies cleanly forward   [SKIP if no schema change]
- [ ] Feature smoke-checked running end-to-end
- [ ] **Certification: Phase 4 complete** — the work is proven, not just written

## Phase 5 — Review & close
- [ ] review-log.md has a round that converged to zero Blocking findings
- [ ] Advisory findings captured as follow-up WOs/COs, not silently absorbed
- [ ] index.md status for this WO set to `done` (or `blocked` with the reason)
- [ ] PR opened into the slice umbrella (per branching.md)
- [ ] **Certification: Phase 5 complete** — work order delivered and traceable
```

Adapt the boxes to the actual work order — a schema-only WO leans on Phase 3's
migration box and `[SKIP]`s the E2E; a pure-UI WO does the reverse. Keep the five
phases and their certification lines; that spine is what makes any execution
resumable and legible to the next agent. If you hit a blocker that needs the
human (see `validation-protocol.md`), stop at the current box, record the blocker
in the checklist and `context.md`, set the WO to `blocked` in `index.md`, and hand
back — don't certify a phase that doesn't hold.
