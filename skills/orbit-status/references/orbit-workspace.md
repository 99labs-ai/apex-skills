# The `.orbit/` workspace folder

Orbit blueprints and work orders are **living planning artifacts**, not one-shot
documents. They live under a `.orbit/` folder at the root of the codebase (or the
working folder if there's no repo yet), so any agent always knows where to find
the plan and can update it as work proceeds. Treat these files as the source of
truth for *the plan*; the code remains the source of truth for *what's built*.

## `.orbit/` is a container of named plan folders

`.orbit/` does **not** hold a blueprint directly. It holds one **plan folder per
project or feature**, and everything for that plan lives inside its folder:

```
.orbit/
  <plan-slug>/              # one folder per project or feature — see naming below
    README.md              # what this plan is + a trimmed copy of these conventions
    blueprint.md           # the PRD half + slice map for this plan
    index.md               # this plan's manifest: slices, WOs, status, ID registries, budget
    slices/
      01-<slug>/           # one folder per slice
        slice.md           # the slice (What & Why, Done looks like, Out of scope, Steps, Deps)
        WO-007-<slug>.md   # its work orders live alongside the slice, in order
        WO-008-<slug>.md
      02-<slug>/
        slice.md
        WO-...
    change-orders/         # this plan's scope-change ledger
      CO-001-<slug>.md
      CO-002-<slug>.md
  <another-plan-slug>/     # a later feature gets its own sibling folder
    README.md
    blueprint.md
    ...
```

A codebase accumulates plan folders over time: the first one is the initial
build, and each subsequent feature or project adds its own sibling folder. They
don't share files — each is a self-contained plan.

### Naming the plan folder

- **Initial build of an empty codebase** → name the folder after the **project**
  (the product/repo name), e.g. `.orbit/taxo-platform/`.
- **A feature or new project inside an existing codebase** → name the folder
  after that **feature/initiative**, e.g. `.orbit/billing-portal/` or
  `.orbit/csv-export/`.

Use a kebab-case slug. If it's not obvious which name to use, ask the user
briefly ("what should we call this plan folder?") rather than guessing.

## Per-plan registries — IDs and budget are scoped to the plan folder

Each plan folder's `index.md` is **its own** registry: its own work-order and
change-order sequences, and its own budget. IDs are unique **within a plan
folder** (see the invariant below), which is the unit a Planner/Blueprint
operates on. Two different plan folders are independent efforts and may each
start their own `WO-001` — they're disambiguated by the folder they live in.
(When you need a project-wide reference, qualify it as `<plan-slug>/WO-014`.)

Throughout the skills, any path written as `.orbit/index.md`,
`.orbit/slices/…`, or `.orbit/change-orders/…` means **inside the current plan
folder** — i.e. `.orbit/<plan-slug>/index.md`, etc.

## Work-order IDs are unique within the plan

A work-order ID identifies one piece of work across the **whole plan**, not
within a single slice. `WO-014` appears exactly once in a plan folder — never two
work orders sharing an ID, even across different slices or decomposition runs.

The plan's `index.md` is the registry that makes this safe. Before assigning IDs
to a new batch, **read this plan's `index.md`, take `Next work-order ID` (or the
highest issued), and continue from there** — monotonic, zero-padded (`WO-001`,
`WO-014`), never reused even for a cancelled work order.

**Invariant — within a plan folder, one ID maps to exactly one work order,
forever.** As a check, the set of IDs across the plan's `slices/**/WO-*.md`
files should have no duplicates and should match the IDs listed in its
`index.md`. The same rule applies to `CO-###` change-order IDs.

## index.md — the manifest the agent keeps current (one per plan folder)

```markdown
# <Plan name> — Orbit index

Plan folder: .orbit/<plan-slug>/ · Blueprint: ./blueprint.md · last updated <date>
Next work-order ID: WO-015
Next change-order ID: CO-003

## Budget (Orbit points)
- Baseline: 100 · Contracted: 106 · Allocated: 108 · **Drift: +2 (absorbed / internal)**
  (Baseline = original estimate · Contracted = baseline + billable changes ·
   Allocated = WO points for decomposed slices + slice estimate for the rest,
   adjusted by change-order deltas · Drift = Allocated − Contracted.
   Allocated = Baseline at the start, so Drift starts at 0.)

## Slices
| #  | Slice            | Pts | Status      | Work orders (status) |
|----|------------------|-----|-------------|----------------------|
| 01 | Foundation       | 38  | in-progress | WO-001 done · WO-002 done · WO-003 in-progress · WO-004 planned |
| 02 | Case Operations  | 62  | planned     | WO-005…WO-008 planned |

## Change log
| CO  | Type   | Summary                               | Δpts | Billing  | Affects           | Status  | Date |
|-----|--------|---------------------------------------|------|----------|-------------------|---------|------|
| 001 | ADD    | Add CSV export to the dashboard       | +6   | billable | Slice 02 (WO-009) | applied | <date> |
| 002 | CHANGE | Attachments must reuse existing model | +2   | absorbed | Slice 03          | applied | <date> |
```

**Status values:** `planned` → `in-progress` → `done`, plus `blocked` (note why)
and `cancelled`. A slice's status is the roll-up of its work orders.

## Maintaining a plan folder (update at any point)

These files are edited continuously, not frozen after creation:
- Blueprint changes (scope, a new slice, a schema decision) → update the plan's
  `blueprint.md` and `index.md` together.
- New work orders for a slice → add them under that slice's folder using the
  plan's next IDs, and list them in `index.md`.
- A slice or work order changes state (a coding agent finishes one or gets
  blocked) → update its status in `index.md`, so the next agent knows what to
  pick up.
- Scope is added/removed/modified after the work exists → write a **change
  order** under the plan's `change-orders/` (next `CO-###`), apply it to the
  affected blueprint/slice/work orders, add a change-log row, and **update the
  Budget block**. See `references/change-orders.md` and the drift model in
  `references/estimation-rubric.md`. Removal = cancel + link the CO, never delete.
- Points stay consistent: work-order points sum to their slice, slices sum to
  Baseline. Warn the user whenever a change pushes **Drift > 0** (internal cost).
- Keep the **real, grounded** model/field names here (see codebase-grounding):
  the plan should match the actual schema so it stays a reliable map.

## On first use

Decide the plan-folder name first (project name for an empty-codebase init;
feature name for a feature in an existing repo). Then:
- If `.orbit/<plan-slug>/` doesn't exist, create it with `README.md`,
  `blueprint.md`, and `index.md` (starting `Next work-order ID: WO-001`, `Next
  change-order ID: CO-001`, and the Budget block with Baseline = Contracted =
  Allocated = the project total, Drift 0), then the `slices/` tree (and
  `change-orders/` when the first change arrives).
- If the plan folder already exists, **read it first** — it's the current plan,
  the ID registries, the budget, and the change log; extend and update it rather
  than starting over.
- If `.orbit/` exists with other plan folders, leave them alone — you're only
  working in this plan's folder.
