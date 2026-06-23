# Review-log template — review converges in rounds

`review-log.md` records the verification of the build as **rounds that
converge**, not a single pass/fail. The work order is not done because "a review
happened" — it's done when a round closes with **zero Blocking findings**. This
file is the evidence that happened.

## The two buckets

Every finding is tagged:

- **Blocking** — the work order isn't done until this is fixed. A failing or
  missing test for an acceptance criterion, a regression in the existing suite, a
  deviation from the blueprint's data model or architecture, a security or
  data-integrity hole, a hardcoded secret, an acceptance criterion not actually
  met.
- **Advisory** — worth noting, not a gate. A cleaner approach, a nice-to-have
  test, a refactor, a follow-up that deserves its own work order.

Keeping the line between them honest is the whole discipline: don't downgrade a
real Blocking finding to Advisory to close the round, and don't inflate Advisory
nitpicks into Blockers and balloon the WO's scope. Advisory items become follow-up
work orders or change orders — they don't get silently folded into this build.

## Three dimensions to review against

Each round, check the work along three axes so review is systematic, not vibes:

1. **Correctness & tests** — does every acceptance criterion have a passing test;
   is the full suite green; does the feature actually work end-to-end (smoke /
   E2E)?
2. **Blueprint & requirement alignment** — does the implementation match the
   slice's *Done looks like*, the blueprint's data model and architecture, and
   the carried-down decisions in `context.md`? A WO that works but contradicts the
   blueprint's schema or topology has a Blocking finding.
3. **Conventions & safety** — does it follow the patterns already in the repo;
   are there secrets, missing env-var docs, N+1s, or missing tenancy/visibility
   checks the blueprint required?

## Template

```markdown
# WO-<id> — Review log

Work order: ../slices/<NN>-<slug>/WO-<id>-<slug>.md

## Round 1 — <date>
**Correctness & tests**
- [Blocking] AC-3 ("deactivating a service removes it from the dropdown") has no test. → add integration test.
- [Advisory] The list query could paginate; fine for now at this scale.

**Blueprint & requirement alignment**
- [Blocking] Created a new `Attachment` model; blueprint says reuse the existing one. → wire to existing model.

**Conventions & safety**
- [Advisory] Extract the duplicated date formatter into the shared util.

**Verdict: CHANGES REQUESTED ❌**  (2 Blocking, 2 Advisory)

## Round 2 — <date>
**Correctness & tests** — AC-3 test added and passing; suite green.
**Blueprint & requirement alignment** — now reuses existing `Attachment` model.
**Conventions & safety** — no new blocking issues.

Advisory carried to follow-up: pagination (note in index for a later WO),
date-formatter extraction (logged as CO/WO candidate).

**Verdict: APPROVED ✅**  (0 Blocking)
```

## The convergence rule

- A round ends in exactly one verdict: **APPROVED** (zero Blocking) or **CHANGES
  REQUESTED** (one or more Blocking).
- On CHANGES REQUESTED, fix every Blocking finding, then run **another round** —
  re-checking all three dimensions, because a fix can introduce a new problem.
- **Completion requires an APPROVED round.** That approved round is the proof the
  work order's *Validation & Definition of Done* actually holds, and it's the
  last box of the checklist's review phase.
- If a Blocking finding can't be resolved without a human (a test that won't pass,
  a missing secret, a destructive action) — stop and escalate per
  `validation-protocol.md`. Don't approve a round to avoid the conversation.
