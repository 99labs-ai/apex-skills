# Change orders

A **change order (CO)** is the auditable record of a scope change made *after* a
slice or its work orders were written. The plan in `.orbit/` is living, but it
shouldn't change silently — when scope is added, removed, or modified, a change
order captures *what* changed, *why*, and *the evidence it happened*, so later
slices and work orders inherit that context instead of being confused by a delta
no one recorded.

Think of it as the project's scope-change ledger: a future agent reading
`.orbit/` should be able to reconstruct not just the current plan but how it got
there and which decisions are now binding.

## When to create one

Raise a change order whenever scope actually shifts — from either direction:
- **User-requested.** The user asks to add a feature, drop something, or change
  how a piece should work, after the relevant slice/work orders already exist.
- **Agent-detected (mid-work).** While grounding, decomposing, or building, the
  agent discovers something that forces a scope change — a schema conflict with
  the real codebase, a blueprint assumption that turned out false, a dependency
  that doesn't exist, or a work order that's blocked in a way that changes the
  plan. Don't quietly work around it; record it.

Trivial wording fixes don't need a CO. The test is whether the *scope* changed:
new or removed work, changed acceptance criteria, a different data shape, or a
deferral/advance of something across slices.

## IDs — their own global sequence

Change orders have their own monotonic, zero-padded sequence — `CO-001`,
`CO-002`… — tracked by `Next change-order ID` in `.orbit/index.md`, separate
from the `WO-###` line. Before writing one, read the index, take the next CO ID,
and bump it afterward. Like work-order IDs, CO IDs are never reused.

## Where it lives

Inside the current plan folder (`.orbit/` holds one folder per project/feature;
paths below are within that plan folder):

```
.orbit/<plan-slug>/
  change-orders/
    CO-001-<slug>.md
    CO-002-<slug>.md
```

Each change order is its own file, and it's listed in `index.md`'s change log
(below).

## Template

```markdown
# CO-<NNN> — <short title of the change>

- **Type:** ADD | REMOVE | CHANGE   (scope added / removed / modified)
- **Date:** <date>
- **Raised by:** <user | agent (mid-work discovery)>
- **Status:** applied | proposed | rejected
- **Points delta:** <+6 | −4 | 0>   (change in Orbit points)
- **Billing:** billable | absorbed   (client pays vs. internal cost)
- **Affects:** Slice <NN> · <WO-0xx, WO-0yy> · blueprint section <…>

## Trigger & evidence
<What happened, concretely. Quote the user's request, or describe what the agent
encountered (the schema conflict, the false assumption, the blocked WO). This is
the proof the change occurred and why — written so a future slice isn't puzzled
by the delta.>

## The change
<Precisely what is added / removed / modified in scope. Use before → after where
it clarifies.>

## Impact & actions taken
- Work orders created: <WO-0xx — title> (added to their slice + index)
- Work orders modified: <WO-0yy — what changed and why>
- Work orders cancelled: <WO-0zz — marked cancelled, not deleted; reason>
- Blueprint / slice edits: <files updated>
- Index updated: yes

## Carry-forward note
<The durable consequence future slices/work orders must honor — e.g. "new
file-attachment features must extend the existing `Attachment` model, not add a
new one", or "HR notifications deferred from Slice 4 to Slice 5". This is the
line that keeps the decision from being relitigated later.>
```

## Applying a change order — the flow

1. **Get the ID.** Read `.orbit/index.md`; take `Next change-order ID`.
2. **Write the CO file** under `.orbit/change-orders/` with the type, the
   trigger & evidence, the change, the impact, and the carry-forward note.
3. **Apply the change to the plan.** Edit `blueprint.md` / the affected
   `slice.md`; create, modify, or cancel work orders accordingly (new work uses
   fresh `WO-###` IDs from the registry). **Removal is a cancellation, not a
   deletion** — mark the work order/slice `cancelled` and point at the CO, so the
   evidence survives.
4. **Update the budget.** Recompute the index Budget block: a *billable* delta
   raises Contracted and Allocated together (no drift); an *absorbed* delta
   raises Allocated only (positive drift = internal cost). If the change makes
   **Drift > 0**, warn the user plainly — "this adds N pts; we're now +N over the
   contracted budget (~$N×100 internal cost). Pass it to the client or absorb
   it?" — and record their decision in the CO's Billing field. (See the drift
   model in `references/estimation-rubric.md`.)
5. **Update the index.** Bump `Next change-order ID`, add a change-log row (with
   the points delta and billing), and reflect any WO/slice status changes.
6. **Present** the change order and the updated plan to the user.

## Reading change orders as context

Change orders are inputs, not just outputs. When grounding a new slice or
decomposing a requirement, **read `.orbit/change-orders/`** — the carry-forward
notes are binding context (deferrals, schema decisions, things explicitly cut).
Honor them rather than re-deriving scope from the original blueprint alone.
