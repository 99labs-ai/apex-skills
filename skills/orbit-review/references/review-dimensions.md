# Review dimensions — what to check, and what's Blocking

Review runs along three dimensions so coverage is systematic, not opportunistic.
Each finding within a dimension is tagged **Blocking** (the change isn't safe to
merge until fixed) or **Advisory** (worth doing, not a gate). This file is the
checklist behind each dimension and the rule for which bucket a finding lands in.

The governing principle: **Blocking protects correctness, the contract, and
safety. Advisory is everything that would make the code better but doesn't put the
merge at risk.** Keep that line honest in both directions — a downgraded blocker
ships a defect; an inflated nitpick blocks sound work.

## 1. Correctness & tests

Does the change do what it's supposed to, and is that proven?

Check:
- Logic is correct; edge cases and error paths handled; no off-by-one, null, or
  boundary holes.
- No concurrency/race issues, no resource leaks, no obvious performance cliffs
  (N+1 queries, unbounded loops over user data).
- **Every acceptance criterion (or stated intent) has a test that exercises it**,
  and the tests actually assert the behavior rather than going through the motions.
- The existing suite still passes — no regressions.
- It runs wired together (a smoke check / E2E on the critical path where there's
  a UI flow), not just in isolation.

**Blocking:** a bug in the change's core behavior; an acceptance criterion with no
test or a failing one; a regression in the suite; a data-integrity hazard; a race
that can corrupt state. **Advisory:** an additional edge-case test worth adding; a
clearer test name; a performance improvement that isn't urgent at current scale.

## 2. Spec & requirement alignment

Does the change match the contract it implements — not just "does it work"?

Check (strongest when an Orbit work order / blueprint exists):
- It satisfies the work order's **Scope** and **Acceptance criteria** — all of
  them, and nothing smuggled in beyond them.
- It honors the **blueprint's decisions**: the data model (reuses the existing
  model named in the blueprint rather than duplicating it), the architecture and
  topology, multi-tenancy isolation, the chosen auth provider, the cost guardrails.
- The non-obvious rules hold — snapshot-vs-live semantics, server-side visibility,
  soft-delete/audit expectations — where the spec called them out.
- It actually closes the work order, rather than doing something adjacent that
  looks similar.

**Blocking:** an unmet acceptance criterion; a new model/field that contradicts or
duplicates the blueprint's schema; a violation of a stated architecture, tenancy,
or visibility rule; scope that silently expands the contract. **Advisory:** a
cleaner way to satisfy the same criterion; a follow-up the spec hinted at but
didn't require.

When there's **no spec**, this dimension weakens to "does it match the stated
intent of the PR/diff" — say so, because alignment can't be checked against a
contract that doesn't exist.

## 3. Conventions & safety

Does it fit the codebase, and is it safe to run?

Check:
- Follows the patterns already in the repo — naming, structure, error handling,
  the libraries and idioms in use. New code reads like the surrounding code.
- **No hardcoded secrets**; new env vars documented; config not committed.
- Inputs validated/escaped; authorization checked server-side, not just hidden in
  the UI; no injection or SSRF surface opened.
- Destructive or irreversible operations (migrations against real data, bulk
  deletes/updates) are guarded, reversible, or flagged for human sign-off.
- No debug code, stray logging of sensitive data, or commented-out blocks left in.

**Blocking:** a hardcoded secret; a missing server-side authorization/tenancy
check; an injection or data-exposure hole; an unguarded destructive operation.
**Advisory:** a style deviation; a refactor to match a repo idiom; extracting a
duplicated helper; tightening a log line.

## Running the dimensions

- Review **all three** every round — a change can be correct, tested, and still
  contradict the blueprint or leak a secret.
- Prefer **independent passes** — a separate subagent per dimension catches what a
  single combined sweep rationalizes past. At minimum, review each dimension on
  its own terms before merging the findings.
- **Cite evidence** per finding: the file and line in the diff, the failing test,
  or the exact blueprint/work-order section it violates.
- Re-run **all three** on each round after fixes — a fix in one dimension can open
  a finding in another. Completion is an APPROVED round with zero Blocking across
  all three.
