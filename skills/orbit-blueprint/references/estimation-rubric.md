# Estimation rubric — Orbit points

99labs estimates work in **Orbit points**. Internally, **1 point = USD $100**
(the agency's reference unit; clients in Mexico/Colombia pay in local currency,
but points are how we size and track work). **`.orbit/` artifacts are written in
points only** — no currency in the files. The agent may translate points to a
cost figure conversationally when useful (e.g. flagging drift), but the plan
itself stays in points.

Points cover **design, development, functional QA, and deployment**. They do
**not** include licenses, hosting, or external services.

## How to estimate (bottom-up, single committed number)

1. **Estimate each slice** from the rubric below, then commit **one** point
   number per slice (you may note the menu's low–high range in reasoning, but
   the committed figure is a single number).
2. **Project total = sum of slice points.** This bottom-up total is the
   committed **baseline budget**; there is no separately-sold number to fit to.
3. When the slice is later decomposed, **the work-order points sum to the
   slice's points**, and slice points sum to the project total. Keep these
   consistent — the plan's arithmetic should always add up.
4. Be **realistic, not optimistic.** Calibrate against the Catojisa reference
   (below): real modules we built and charged. If your estimate for a similar
   module is far off those, reconsider.

## Changes & improvements to existing systems

| Work | Points |
|---|---|
| Small bug or one-off visual tweak | 1–3 |
| Text, filter, status, or simple permission change | 2–5 |
| New field with validation and UI | 4–8 |
| New simple report with filters | 6–12 |
| New business rule in an existing workflow | 8–18 |
| New automation or notification | 10–22 |
| New screen within an existing module | 12–25 |
| New submodule connected to data/permissions | 25–45 |
| New module with its own workflow | 45–90 |

## New projects (full modules)

| Module | Points |
|---|---|
| Auth, RBAC, base permissions | 30–40 |
| UI kit / shared design system | 25–35 |
| Executive dashboard by role | 25–40 |
| Basic CRUD with permissions | 20–30 |
| Module with multi-state workflow | 35–55 |
| Client / external portal | 50–70 |
| CRM / Pipeline | 35–50 |
| Helpdesk / ticketing | 35–50 |
| SLA and escalations | 30–45 |
| Advanced reporting | 30–45 |
| External integration (per integration) | 15–35 |
| Full headless API | 60–120 |

## Modifiers (apply to the affected estimate, then commit a number)

| Condition | Adjustment |
|---|---|
| Touches portal, permissions, or critical SLA | +20–35% |
| Data migration or backfill | +15–25% |
| Modifies a flow already in production | +10–20% |
| Guaranteed fixed price | +15% |
| Urgent (start < 2 weeks) | +20% |

Note which modifiers you applied in the slice's estimate reasoning so the number
is defensible.

## Calibration reference — modules built in Catojisa

Real modules, with what they were sized/charged. Use these to sanity-check.

| Module | Points |
|---|---|
| Base infrastructure + auth + RBAC | 38 |
| Shared UI system | 32 |
| Executive dashboard | 34 |
| Clients & contacts | 40 |
| Services & subservices | 26 |
| Flow templates | 46 |
| Scheduling & recurrences | 54 |
| Operational tasks | 58 |
| Projects | 48 |
| Helpdesk | 42 |
| SLA & escalations | 38 |
| Client portal | 62 |
| CRM / Pipeline | 44 |
| Reporting | 38 |
| Notifications | 36 |

## Retainers (reference only — not part of a project estimate)

| Plan | Points/mo |
|---|---|
| Estabilidad | 20 |
| Operación | 45 |
| Evolución | 80 |
| Partner | 120 |

## Drift model (how scope changes affect the budget)

The estimate isn't frozen — scope changes move it, and we track that so we never
quietly eat cost. Definitions kept in `.orbit/index.md`:

- **Baseline:** the original bottom-up project total. Set once when the blueprint
  is written.
- **Contracted:** baseline **+ the point deltas of change orders marked
  billable** (the client agreed to pay for them). This is the work we're paid for.
- **Allocated:** the current best total of real work. Defined precisely so it
  always starts equal to Baseline: for each slice, count its **work-order points
  once the slice is decomposed**, otherwise count its **slice estimate**. So
  `Allocated = Σ(WO points of decomposed slices) + Σ(slice estimate of
  not-yet-decomposed slices)`, then adjusted by change-order deltas. Because a
  slice's work orders sum to its slice estimate, decomposing a slice doesn't move
  Allocated — only a deliberate re-estimate or a change order does.
- **Drift = Allocated − Contracted.** Drift `> 0` means we're doing more work
  than we're paid for — **internal cost** (≈ points × $100). Drift `< 0` means
  we came in under. At project start (nothing decomposed, no changes) Allocated =
  Baseline = Contracted, so Drift = 0.

Each change order therefore carries a **point delta** (e.g. `+6`, `−4`) and a
**billable vs. absorbed** flag:
- **Billable** → raises Contracted *and* Allocated together → no drift; the
  client covers it.
- **Absorbed** → raises Allocated only → positive drift → internal cost.

**Warn on any net overage.** The moment a change makes Drift `> 0`, the agent
tells the user plainly: we're now N points over the contracted budget (≈ N×$100
internal cost), and offers the choice — pass it to the client (mark the change
billable) or absorb it. Either way the change order and the index record it, so
it's available for a post-mortem when something was under-estimated or added that
we hadn't foreseen.
