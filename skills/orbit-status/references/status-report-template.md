# Status report template — internal and client-facing

Two renderings of the same underlying read. Pick the mode from the user's intent:
default to **internal**; switch to **client-facing** when they ask for "a client
update", "something to send the client", or similar. The difference is not tone —
it's *what numbers are allowed to appear.* Client mode never shows points,
dollars, drift, or internal cost.

Both are built from the plan's `index.md`, its slices/work orders/change orders,
and the git state (see the skill). Scale the report to the plan — a two-slice
plan doesn't need a sprawling table.

## Internal mode

```markdown
# <Plan name> — status · <YYYY-MM-DD>

**60% of slices done** (3 of 5) · overall: on track · plan last updated <date>

## Budget (Orbit points · 1 pt = $100)
| Baseline | Contracted | Allocated | Drift |
|----------|-----------|-----------|-------|
| 100 ($10,000) | 106 ($10,600) | 108 ($10,800) | **+2 pts (~$200) absorbed** |

Read: one billable change (+6) lifted Contracted; one absorbed change (+2) is
internal cost we're eating. We're ~$200 over contracted, all absorbed.

## Slices & work orders
| #  | Slice            | Pts | Status      | Work orders |
|----|------------------|-----|-------------|-------------|
| 01 | Foundation       | 38  | done        | WO-001–004 done |
| 02 | Case Operations  | 62  | in-progress | WO-005 done · WO-006 in-progress · WO-007–008 planned |
| 03 | Automation       | 8   | planned     | WO-009 planned |

## Plan vs. git
- ⚠️ **WO-005 marked `done` but `wo/WO-005-…` is not merged** — verify it shipped or fix the status.
- ⚠️ **`wo/WO-004-…` is merged but index shows it under a done slice** — consistent ✓ (noted for completeness).
- Otherwise ✓ plan matches git.

## Blockers
- **WO-006** is `in-progress`, blocked on a missing WorkOS app credential
  (recorded in its execution context). Needs the secret to finish.

## Next up
- **WO-007 — "Service detail page"** (deps WO-005, WO-006): ready once WO-006
  unblocks. Natural next pickup for orbit-execute.
```

The reconciliation findings (the `⚠️` lines) are the highest-value part — keep
them prominent, not buried. If everything lines up, the whole section is a single
`✓ plan matches git`.

## Client-facing mode

```markdown
# <Project name> — progress update · <YYYY-MM-DD>

We're roughly **60% through the planned build** and on track.

**Done**
- Foundation: accounts, sign-in, and the core configuration are in place.
- Case operations (first half): cases can be opened and advanced through stages.

**In progress**
- The case detail and service views — wiring up now.

**Coming next**
- Automated reminders and the reporting view.

We'll have the next milestone (full case operations) ready to demo by <date>.
```

Notes on the client view:
- **No points, dollars, drift, or internal cost — ever.** If a number would
  reveal budget or effort, leave it out.
- Talk in **milestones (slices)** and user-visible outcomes, not work-order IDs
  or branch names.
- Keep blockers honest but framed around impact and what's needed, and only
  surface a blocker the client can actually act on or should know about (e.g. "we
  need access to your payment provider account"). Internal blockers stay internal.
- A demo date or next milestone is usually the most useful line to a client —
  lead toward it.

## Choosing what's "done"

For both modes, a unit is **done** only when the plan says so *and* git agrees
(its branch merged). When they disagree, internal mode flags it; client mode
counts it conservatively — don't report something as delivered to a client if its
code hasn't actually merged.
