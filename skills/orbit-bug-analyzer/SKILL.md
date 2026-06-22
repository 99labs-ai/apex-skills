---
name: orbit-bug-analyzer
description: >-
  Analyze a bug report end-to-end: reproduce and understand it, diagnose the
  likely root causes (ranked, with evidence read from the real code), propose
  test cases and ranked fixes with a clear recommendation, and write it all into
  a Bug Analysis markdown document — which can then be converted into Orbit
  slices and work orders for the fix. Use this whenever the user shares a bug,
  error, stack trace, crash, regression, failing behavior, incident, or "why is
  this broken / not working" — including phrases like "analyze this bug",
  "investigate this error", "root cause", "debug this", "what's causing this",
  "triage this issue", or pastes logs/a stack trace/a screenshot of an error.
  Trigger even if they don't say "bug": a description of something behaving
  wrong, an exception, or a tracker ticket (Sentry/Linear/Jira) all qualify.
  Companion to orbit-blueprint and orbit-work-orders — the analysis feeds that
  pipeline.
---

# Orbit Bug Analyzer

## What this produces

A **Bug Analysis** markdown document that turns a raw report into something
actionable: severity and impact, a reliable reproduction, **ranked root-cause
hypotheses backed by evidence from the actual code**, test cases (including a
failing test that will guard against regression), and **ranked fix options with
one clear recommendation**. Then — only on the user's approval — it converts the
recommended fix into Orbit **work orders** (or a slice, if it's large), reusing
the orbit-work-orders conventions so the fix inherits `.orbit/` structure, ids,
estimation, branching, and the validation gate.

The guiding principle: **diagnose against the real code, never from intuition.**
A root cause asserted without reading the relevant files is a guess, and guesses
sent to a coding agent waste a cycle. Logs and stack traces tell you *where* to
look; the analysis earns its value by actually looking.

## Phase 1 — Intake the report

Gather whatever the user has, from any of these:
- **Description + reproduction:** what they did, expected vs. actual behavior,
  steps, and the environment (browser/OS, app version, user role, data state).
- **Logs / stack traces / error messages:** pasted or in a file — these point
  you at the failing files and lines.
- **Screenshots / recordings:** read images natively for UI bugs and error
  dialogs.
- **A tracker:** if the report lives in Sentry / Linear / Jira and a connector is
  available, pull it; if not connected and the user wants it, search the
  connector registry and suggest connecting.

If something essential is missing (repro steps, environment, how often it
happens, whether it's new since a deploy), ask — but if the user can't supply it,
proceed with reasonable assumptions flagged inline rather than stalling.

## Phase 2 — Ground in the code (mandatory in a real repo)

Before forming any theory, **read the code the evidence points to.** Open the
files/lines from the stack trace, the function that misbehaves, the schema if
data is involved, and the recent history around the area (`git log`/blame — "what
changed lately" is often the answer). `references/codebase-grounding.md` has the
procedure for finding schema and code per stack. The same rule as the rest of the
Orbit family: the code is the source of truth, not `CLAUDE.md` or memory.

## Phase 3 — Reproduce & understand

Establish a reliable reproduction, or state plainly why you can't (and what
would make it reproducible). Trace the actual execution path to the point where
behavior diverges from expected. Note the **blast radius**: who/what is affected,
how often, and whether there's data-integrity or security risk — this drives
severity.

## Phase 4 — Root-cause hypotheses (ranked, with evidence)

List the candidate causes **ranked by probability**, each with the evidence for
and against drawn from the code/logs, and how to confirm it. Mark the most
likely. Separate the **proximate cause** (the line that throws) from the
**underlying cause** (why the system got into that state) — fixing only the
former often leaves the bug alive in another form.

## Phase 5 — Test cases

- **Reproduction test:** the minimal inputs/steps that trigger the bug.
- **Failing test (regression guard):** a unit/integration/E2E test that captures
  the bug — written to **fail now and pass once fixed**. Name the file/area it
  belongs in. This becomes the fix work order's Definition of Done.
- **Edge cases to cover** so the fix doesn't just mask the symptom or reintroduce
  it nearby.

## Phase 6 — Proposed solutions (ranked) + recommendation

Propose fixes **ranked**, each with: what changes (named files), tradeoffs, risk,
rough **point size** (use the estimation rubric — a small bug is typically 1–3),
and whether it's a quick patch or a deeper fix of the underlying cause. Call out
any data migration/cleanup, and flag anything that touches production data or is
otherwise destructive (the executing agent must pause for the human there).
**Recommend one** and say why.

Also classify **severity** (Critical / High / Medium / Low) from impact ×
frequency, so the user can decide whether it jumps the queue.

## Write the Bug Analysis document

Read `references/bug-analysis-template.md` for the structure and a worked
example, then write the document. Default location: if the bug clearly belongs to
an existing `.orbit/<plan-slug>/` plan, save it under
`.orbit/<plan-slug>/bugs/BUG-<slug>.md`; otherwise save a standalone
`BUG-<slug>-analysis.md` the user can place. Present it.

## Convert to slices / work orders (only on approval)

Don't auto-build. After the user approves the recommended fix, convert it using
the **orbit-work-orders** conventions (and orbit-blueprint if a brand-new slice
or plan folder is needed):
- **Small bug** → one or two **work orders** in the relevant `.orbit/` plan
  folder (or a `bugfix-<slug>` plan folder if it doesn't belong to one), each
  carrying its points, an id-based fix branch, and **the failing test from Phase
  5 in its Validation & Definition of Done**.
- **Larger / multi-part fix** → a **slice** with its work orders.
- **If the bug surfaced mid-build and changes already-agreed scope**, raise a
  **change order** (with its point delta and billable/absorbed flag) instead of
  or alongside the work orders, so the budget and history stay honest.

Hand the recommended fix's scope, files, and failing test to the work-orders
flow so the fix is built and verified like any other Orbit work.

## Quality bar

- **Evidence over intuition.** Every hypothesis cites something real — a line of
  code, a log, a recent commit. No code read, no confident root cause.
- **Proximate vs. underlying.** Always ask whether the obvious fix addresses why
  the bad state happened, or just the symptom.
- **Ship a failing test.** The fix isn't done until a test that used to fail now
  passes — that's the regression guard and the work order's DoD.
- **Right-size the response.** A one-line CSS bug doesn't need a five-option
  treatise; a data-corruption bug does. Match depth to severity.
- **Be honest about uncertainty.** If you can't reproduce it or the cause is
  genuinely ambiguous, say so and propose the cheapest experiment that would
  disambiguate — don't manufacture false confidence.
