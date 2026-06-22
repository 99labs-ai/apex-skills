# Bug Analysis template + worked example

Use this structure. Keep it proportional to severity — a trivial bug fills a few
lines per section; a serious one earns full depth.

---

## Template

```markdown
# Bug Analysis — <short title>

- **ID:** BUG-<slug>
- **Severity:** Critical | High | Medium | Low   (impact × frequency)
- **Status:** analysed | fix-proposed | converted
- **Source:** <user report | Sentry link | Linear/Jira KEY>
- **Affected area:** <module / route / model>
- **Environment:** <browser/OS · app version · user role · data state>

## Summary
<1–3 sentences: what's broken and the impact.>

## Reproduction
- **Steps:** <minimal steps / inputs>
- **Expected:** <…>   **Actual:** <…>
- **Frequency:** <always | intermittent ~n%>   **Repro:** <reliable | flaky | couldn't reproduce + why>

## Evidence
<Stack trace / logs / screenshot references, AND the specific code read
(`path/file.ts:120`) that bears on the cause. This section proves the analysis
is grounded in real code, not intuition.>

## Root-cause hypotheses (ranked)
1. **<most likely>** — <mechanism>. For: <evidence>. Against: <evidence>. Confirm by: <check>.
2. **<next>** — <…>
- **Proximate cause:** <the line/condition that fails>
- **Underlying cause:** <why the system reached that state>

## Test cases
- **Reproduction test:** <inputs/steps that deterministically trigger it>
- **Failing test (regression guard):** <unit/integration/E2E; the file/area it lives in;
  written to fail now and pass once fixed>
- **Edge cases to cover:** <so the fix doesn't mask or relocate the bug>

## Proposed solutions (ranked)
1. **<recommended fix>** — <what changes, named files>. Tradeoffs: <…>. Risk: <…>.
   Size: <pts>. Quick-patch vs. root-fix: <…>. Data/migration: <…>.
2. **<alternative>** — <…>
- **Recommendation:** <which, and why.>

## Conversion plan
<How this becomes Orbit work: small → WO(s) in <plan-slug> (or a bugfix plan
folder); large → a slice. Note the fix branch, that the Phase-5 failing test is
the work order's Definition of Done, and whether a change order is needed (if it
shifts agreed scope mid-build).>
```

---

## Worked example (abridged)

```markdown
# Bug Analysis — Dashboard task count wrong for Members

- **ID:** BUG-member-task-count
- **Severity:** High   (wrong data shown to every Member; daily)
- **Status:** fix-proposed
- **Source:** Linear NS-412 + user screenshot
- **Affected area:** Dashboard · `app/api/tasks/route.ts`, `lib/db/queries/tasks.ts`
- **Environment:** web · v1.4.2 · role = Member · any project with archived tasks

## Summary
Members see an inflated "open tasks" count on the dashboard — archived tasks are
being counted. Admins are unaffected.

## Reproduction
- **Steps:** log in as a Member with ≥1 archived task → open Dashboard → compare
  the count badge to the visible list.
- **Expected:** count = open tasks. **Actual:** count includes archived.
- **Frequency:** always, for Members with archived tasks. **Repro:** reliable.

## Evidence
- `lib/db/queries/tasks.ts:64` — `countTasks()` filters by `assigneeId` and
  `status != 'done'` but **omits** `archivedAt IS NULL`.
- The list query (`listTasks()` :88) *does* filter `archivedAt IS NULL`, which is
  why the badge and the list disagree.
- `git log` shows archiving was added in NS-380 (2 weeks ago); `countTasks` was
  not updated then.

## Root-cause hypotheses (ranked)
1. **Missing `archivedAt IS NULL` predicate in `countTasks()`** — the count query
   was never updated when archiving shipped. For: the two queries differ on
   exactly that predicate; timing matches NS-380. Against: none. Confirm by:
   adding the predicate and re-running the repro.
- **Proximate cause:** `countTasks()` returns archived rows.
- **Underlying cause:** archiving (NS-380) updated reads but missed the count
  aggregate — no shared query/filter, so they drifted.

## Test cases
- **Reproduction test:** seed a Member with 2 open + 1 archived task → assert
  badge = 2.
- **Failing test (regression guard):** integration test on `countTasks()` in
  `lib/db/queries/tasks.test.ts` asserting archived tasks are excluded — fails
  today.
- **Edge cases:** task archived *and* done; Admin view unchanged; zero-task user.

## Proposed solutions (ranked)
1. **Add `archivedAt IS NULL` to `countTasks()`** (recommended) — one predicate in
   `lib/db/queries/tasks.ts`. Tradeoffs: none. Risk: low. Size: 2 pts. Root-fix
   for this symptom; no migration.
2. **Extract a shared `openTasksFilter` used by both list and count** — also
   prevents the *next* drift. Risk: low-moderate (touches two call sites). Size: 4
   pts. Quick-patch vs root-fix: this is the deeper fix of the underlying cause.
- **Recommendation:** do #1 to stop the bleeding now; strongly consider #2 as a
  small follow-up so reads and counts can't diverge again.

## Conversion plan
Small bug → one work order in `.orbit/taskflow/` under a `slice/bugfix-…`
umbrella (or appended to the Dashboard slice), branch `wo/WO-0NN-fix-task-count`,
with the failing `tasks.test.ts` case as its Definition of Done. No change order
(not a scope change — a defect in delivered work). If #2 is taken, it's a second
work order.
```

Aim for this: evidence with real file:line references, a proximate-vs-underlying
split, a failing test named, and a ranked recommendation sized in points.
