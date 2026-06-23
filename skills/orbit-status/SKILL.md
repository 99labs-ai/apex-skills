---
name: orbit-status
description: >-
  Report the status of an Orbit plan — read the .orbit/ plan folder and the git
  state, then summarize progress, budget/point drift, blockers, and what to pick
  up next. Reconciles what the plan claims against what git actually shows, and
  can render either an internal report (points, dollars, drift, absorbed vs.
  billable) or a client-facing one (milestones and progress, no internal cost).
  Use this whenever the user wants a read on where a project stands — including
  phrases like "status", "where are we", "how's the project going", "what's
  left", "are we over budget", "what's blocked", "what's next", "give me a
  standup", or "a client update on this". Trigger when the user wants visibility
  into an existing Orbit plan rather than to plan, build, or debug.
---

# Orbit Status

## What this produces

A point-in-time **status report** for an Orbit plan, read from the plan's
`.orbit/` folder and the repository's git state. It exists because the plan is a
living set of files that accrue slices, work orders, change orders, and a budget
— and nobody wants to reconstruct "where are we" by hand. This skill is the
read-back: it turns the plan plus the code into a clear answer to *how far along
are we, what's it costing, what's stuck, and what's next.*

It renders in one of two modes:

- **Internal (default):** the full picture — progress, the budget block (Baseline
  / Contracted / Allocated / **Drift**) in points *and* dollars (1 point = $100
  internally), absorbed-vs-billable change orders, blocked work orders, and where
  internal cost is being eaten.
- **Client-facing (on request):** milestones and progress only — slices done /
  in progress / upcoming and what's next — with **no points, no dollars, no
  drift**. Safe to paste into a client update.

This skill **only reads.** It never changes the plan's status, budget, or
files (except, on explicit request, saving a status snapshot — see below). It's a
mirror, not a hand on the controls.

## What it reads

- **The plan's `index.md`** — the manifest: slice and work-order statuses, the
  Budget block, the change log, and the ID registries. This is the primary
  source. `references/orbit-workspace.md` describes its shape; the budget/drift
  model is in `references/estimation-rubric.md`.
- **The slices and work orders** (`slices/**/slice.md`, `WO-*.md`) — for titles,
  dependencies, and the acceptance context behind a status.
- **The change orders** (`change-orders/CO-*.md`) — for what moved the budget and
  whether each delta was billable or absorbed.
- **Git state** — the branches (`wo/<id>-…`, `slice/<NN>-…`) and which have open
  or merged PRs. This is what lets the report compare the *plan* to *reality*.

If there's no `.orbit/` folder, say so plainly — there's no plan to report on yet
(point them at orbit-blueprint). If `.orbit/` holds **several plan folders**,
default to the one named or in context; if none is specified, list them with a
one-line roll-up each and ask which to drill into.

## The core move — reconcile the plan against git

The most valuable thing this skill does is catch the plan **drifting from the
code.** `index.md` records what someone *said* happened; git records what
actually merged. They fall out of sync, and a silent mismatch is exactly what a
control tower should surface. Cross-check and flag:

- A work order marked **`done`** in the index whose `wo/<id>-…` branch **never
  merged** (claimed done, isn't).
- A `wo/<id>-…` branch that **is merged** while the index still says `planned` or
  `in-progress` (done in reality, plan is stale).
- A work order marked **`blocked`** with no recorded reason, or `in-progress`
  with no branch at all.
- A slice roll-up status that disagrees with its work orders' states.

Report these loudly under their own heading. When everything lines up, say so
(`✓ plan matches git`) — that's a real signal too. Where you can't access git,
state that and report from the index alone rather than guessing.

## Compute the budget read (internal mode)

From `index.md`'s Budget block, report the four numbers in **points and dollars**
and give a one-line interpretation:

- **Baseline** (original committed total), **Contracted** (baseline + billable
  change deltas), **Allocated** (current best total of real work), and **Drift =
  Allocated − Contracted.**
- Translate to dollars at 1 pt = $100, and read the drift in plain terms — e.g.
  "Allocated 108 / Contracted 106 → **+2 pts (~$200) absorbed, internal cost**",
  or "on budget, Drift 0." Distinguish **billable** drift (client agreed, no
  internal cost) from **absorbed** drift (we're eating it) — the latter is the
  number to flag.

Don't recompute the budget from scratch or "correct" it — read what the plan
records. If the budget block looks internally inconsistent (e.g. slice points
don't sum to Baseline), note it as a finding rather than silently fixing it; the
fix belongs in orbit-work-orders, not here.

## Report structure

Read `references/status-report-template.md` for both modes with a worked example.
The internal report, in order:

1. **Headline** — plan name, % of slices done, overall state, last-updated date.
2. **Budget** — the four numbers in points + dollars, with the drift read.
3. **Slices & work orders** — a table: each slice's roll-up status and its work
   orders' states, points per slice.
4. **Plan-vs-git reconciliation** — the mismatches from the section above, or
   `✓ plan matches git`.
5. **Blockers** — blocked work orders, their reasons, and what each waits on.
6. **Next up** — the lowest-ID `planned` work order whose `Depends on` are all
   `done` (the natural pick for orbit-execute), plus any others now unblocked.

**Client-facing mode** drops sections 2 and 4 entirely, states progress as
milestones (slices) rather than work orders where possible, and never mentions
points, dollars, drift, or internal cost. When in doubt about whether a detail is
client-safe, leave it out.

## Output — present by default, save only on request

Present the report in chat. **Don't write anything to the plan folder unless the
user asks** — the report is a view, not an artifact, and unsolicited files
clutter the plan. If they want a trail (a weekly snapshot, something to attach to
an update), save it to `.orbit/<plan-slug>/status/<YYYY-MM-DD>-status.md`,
creating the `status/` folder if needed, and tell them where it went. A saved
snapshot is a dated copy, never an edit to `index.md` or any plan file.

## Quality bar

- **Read-only.** Never change a status, a point, or the budget. The plan owns its
  own state; this skill reflects it. The one exception is saving a snapshot the
  user explicitly asked for.
- **Reconcile, don't trust blindly.** The headline number comes from `index.md`,
  but always check it against git and flag the gaps. A status report that just
  echoes a stale index is worse than none.
- **Right audience, right numbers.** Internal mode shows the money and the drift;
  client mode shows neither. Never leak points, dollars, or absorbed cost into a
  client-facing report.
- **Surface drift early and plainly.** If absorbed drift is positive, say it in
  dollars — "we're ~$600 over contracted, internally absorbed" — not buried in a
  table. Early visibility is the entire point.
- **Honest about gaps.** No git access, an inconsistent budget block, a `blocked`
  WO with no reason — report these as findings. Don't paper over a plan that
  doesn't add up.
