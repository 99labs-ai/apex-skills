# Validation & Definition of Done

A slice or work order is not "done" when the code is written — it's done when
it's **proven to work** and a human could rely on it. Every unit of work ends
with this gate. Bake it into the work order's *Validation & Definition of Done*
section and treat it as the completion contract, not a suggestion.

The reason this matters: a coding agent that stops at "the code looks correct"
hands back work that silently fails in review or production. Proving it works —
and being honest when you can't — is what makes the agent trustworthy enough to
run with little supervision.

## What to build and run

- **Unit + integration tests covering the acceptance criteria.** Business logic
  and API/route handlers (Vitest or Jest + supertest on Node/Next.js; pytest
  for Python services). Each acceptance-criteria bullet should map to at least
  one test, so "all criteria pass" is a thing you can actually run.
- **One end-to-end test (Playwright) on the slice's critical user journey** —
  the main path a real user takes through what this work delivers. A single
  solid happy-path E2E per slice is worth more than a pile of brittle ones; add
  a key failure-path E2E only where it genuinely matters.
- **Smoke check.** Actually run the app/service and exercise the feature once
  (manually or via the E2E) to confirm it works wired together, not just in
  isolation.
- **Run the existing suite** so the change didn't break anything upstream.

Scale the effort to the work: a schema-only work order is verified by its
migration applying and a seed assertion; a UI flow earns the full E2E.

## Definition of done — every box, honestly

- [ ] Every acceptance criterion has a passing test
- [ ] Critical-path E2E passes
- [ ] Full test suite is green — no regressions
- [ ] Feature verified running end-to-end (smoke check)
- [ ] If schema changed: the migration applies cleanly forward
- [ ] No secrets hardcoded; new env vars documented

Do not mark the work complete until every applicable box is checked. "I wrote
the code and it looks right" is not done.

## When to stop and ask the human-in-the-loop

The agent is expected to push through ordinary problems on its own. But it
should **stop and ask the human — rather than guess, skip a test, or declare a
false success —** in these cases:

- **Tests won't run or won't pass** after a reasonable, honest attempt: the
  environment won't cooperate, the expected behavior can't be reproduced, or a
  failure resists diagnosis. Report exactly what was tried and the precise
  error, so the human can help quickly.
- **A required secret, env var, service, or access is missing** and can't be
  safely self-provisioned: API keys, a database URL, an auth-provider app
  (WorkOS / Clerk / BetterAuth), R2 bucket credentials, a third-party account.
  Name precisely what's needed and why.
- **Before any destructive or irreversible action:** migrations against real or
  shared data, deletions, bulk updates, or anything that could cause data loss
  or a cost spike. Describe the action and wait for an explicit go-ahead.

Asking for help in these situations is the correct, expected behavior — it is
never a failure. What is not acceptable: faking a pass, commenting out or
weakening a failing test, mocking away the thing under test, or marking work
done to avoid the conversation. When blocked, leave the work in a clear state,
summarize progress and the blocker, and hand back to the human.
