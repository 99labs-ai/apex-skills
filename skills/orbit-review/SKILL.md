---
name: orbit-review
description: >-
  Review a code change — a working-tree diff, a branch, or a PR — in disciplined
  rounds, splitting every finding into Blocking (must fix before merge) and
  Advisory (worth noting, not a gate), across three dimensions: correctness &
  tests, spec/requirement alignment, and conventions & safety. When an .orbit/
  plan is present it reviews against the work order's acceptance criteria and the
  blueprint's decisions, so findings trace to the contract, not just taste. Use
  whenever the user wants code reviewed before merge — including "review this",
  "review my PR", "is this ready to merge", "check this diff", "review WO-007's
  branch", or after a work order is built. Iterates: re-review after fixes until a
  round converges with zero Blocking findings.
---

# Orbit Review

## What this produces

A **review verdict** on a code change — **APPROVED** (zero Blocking findings) or
**CHANGES REQUESTED** (one or more) — backed by findings each tagged **Blocking**
or **Advisory** and grounded in the actual diff. Review is run as **rounds that
converge:** the change is reviewed, blocking findings are fixed, and it's
re-reviewed until a round comes back clean. The skill's value is that "reviewed"
means *converged to zero blockers against a real standard*, not "someone glanced
at it."

This is the standalone reviewer. The orbit-execute skill runs this same
discipline inline as it builds a work order; orbit-review lets you point it at
**any** change — a PR from a teammate, a branch you're about to merge, your
uncommitted work — whether or not it came from an Orbit plan.

It complements a generic linter or the built-in code review: its edge is
**traceability**. When the change implements an Orbit work order, orbit-review
checks it against *that work order's acceptance criteria* and *the blueprint's
decisions* — so a change that passes lint but quietly contradicts the agreed data
model or misses an acceptance criterion is caught.

## Phase 1 — Establish what you're reviewing, and against what

**What changed.** Determine the diff under review, in this precedence:
- A specific **PR** if named (use `gh pr diff`); a **branch** vs. its base
  (`git diff <base>...<branch>`, base usually the slice umbrella or `main`); or
  the **working-tree diff** (`git diff` / staged) if they just say "review this".
- Confirm the scope out loud in one line ("Reviewing `wo/WO-007-…` vs
  `slice/02-…`, 8 files") so there's no ambiguity about what's in and out.

**Against what standard.** Find the contract the change is supposed to satisfy,
best available first:
- **An Orbit work order** — if the branch name carries a `WO-<id>` or the user
  names one, read it from `.orbit/<plan-slug>/slices/**/WO-<id>-*.md`: its
  *Acceptance criteria*, *Scope*, and *Validation & Definition of Done*. Read the
  blueprint header it inherits for the data-model and architecture decisions.
  This is the strongest standard — review becomes "does the code meet this
  contract", and `references/validation-protocol.md` defines the bar.
- **A PR description / linked issue** — if there's no Orbit plan, use the stated
  intent as the standard.
- **The diff itself** — with neither, infer intent from the change and review for
  internal correctness, tests, and convention-fit. Say you're doing this, since
  "matches intent" is weaker without a spec.

## Phase 2 — Review across three dimensions

Review every change along all three axes, so it's systematic rather than
whatever catches your eye. `references/review-dimensions.md` details each and what
lands in Blocking vs. Advisory.

1. **Correctness & tests** — does it do what it should; are there bugs, broken
   edge cases, races; does **every acceptance criterion have a passing test**; is
   the suite green; does it actually run (smoke/E2E where there's a UI flow)?
2. **Spec & requirement alignment** — does it match the work order's acceptance
   criteria and the blueprint's data model, architecture, and carried-down
   decisions? A change that works but contradicts the agreed schema/topology is a
   **Blocking** finding, not a nitpick.
3. **Conventions & safety** — does it follow the patterns already in the repo;
   any hardcoded secrets, missing env-var docs, N+1s, missing tenancy/visibility
   checks, undefended inputs, or destructive operations without guards?

**Tag every finding Blocking or Advisory and keep that line honest.** Blocking =
the change isn't safe to merge until it's fixed (a failing/missing test for an
acceptance criterion, a regression, a security or data-integrity hole, a
deviation from the blueprint, a hardcoded secret). Advisory = worth doing but not
a gate (a cleaner approach, a nice-to-have test, a follow-up). Don't downgrade a
real blocker to get to APPROVED, and don't inflate nitpicks into blockers and
hold up a sound change.

**For a thorough review, run the dimensions as independent passes** — ideally
dispatch a separate subagent per dimension (or at least review each pass on its
own terms). A reviewer looking only for security issues finds what a
correctness-focused pass skims past; independence catches more than one sweep
does. Cite real evidence for each finding — a file and line, the failing test,
the blueprint section it contradicts — the way the rest of the Orbit family
demands evidence over intuition.

## Phase 3 — Verdict, and converge

Each round ends in exactly one verdict:

- **CHANGES REQUESTED ❌** — one or more Blocking findings. List them first, each
  with the file/line and the concrete fix, then the Advisory items separately.
- **APPROVED ✅** — zero Blocking findings. Note any Advisory items as suggested
  follow-ups (in an Orbit plan, these become follow-up work orders or change
  orders — not silent scope creep into this change).

On CHANGES REQUESTED, the change gets fixed (by you if asked, or by whoever owns
it) and **re-reviewed — a fresh round across all three dimensions**, because a fix
can introduce a new problem. **Completion requires an APPROVED round.** If a
blocking finding can't be resolved without a human — a test that won't pass, a
missing secret, a destructive migration — stop and escalate per
`references/validation-protocol.md` rather than approving to move things along.

## Output — present, and post to the PR only if asked

Present the review in chat: the verdict, Blocking findings (with fixes), then
Advisory. **Don't post to the PR or write files unless the user asks.** If they
want it on the PR, post the findings as review comments (`gh pr review` /
inline comments), keeping Blocking and Advisory clearly separated so the author
knows what gates the merge. If the change implements a work order, offer to record
the verdict in the plan's execution review-log so the trail is complete.

## Quality bar

- **Converged, not glanced.** "Reviewed" means a round reached zero Blocking
  findings against a real standard — not that comments were left.
- **Trace to the contract.** When a work order or blueprint exists, every
  alignment finding points at the specific acceptance criterion or decision it
  violates. That traceability is the reason to use this over a generic linter.
- **Evidence over intuition.** Each finding cites the diff line, the failing
  test, or the spec section. No "this feels wrong" without a referent.
- **Honest Blocking/Advisory split.** The line between "must fix" and "nice to
  have" is the whole signal. Protect it in both directions.
- **Independent passes catch more.** Review the dimensions separately, ideally
  with subagents; a single combined sweep misses what a focused one wouldn't.
- **Escalate, don't rubber-stamp.** A blocker you can't resolve goes to the human;
  never approve a round to avoid the conversation.
