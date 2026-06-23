# Implementation-plan template — plan before bodies

`implementation-plan.md` is written in **Phase 2, before any code**. Its job is to
turn the work order's *Scope* into a concrete build order so the implementation is
a transcription of a plan, not improvisation. The discipline that makes it
valuable: **define the shape before the substance** — every file, signature, and
data flow named up front, so the hard thinking happens once and the build just
executes it.

A plan written this way also makes the work resumable and reviewable: another
agent (or the reviewer) can see exactly what was intended versus what got built.

## What a good plan contains

1. **Files to be touched, grouped by area.** List every file the WO will create
   or edit, grouped by layer/module (schema, API, UI, jobs, tests). Mark each
   `new` or `edit`. This is the map; if a file isn't here, building it is a
   deviation worth noticing.
2. **Signatures & interfaces, defined before bodies.** For each new function,
   endpoint, component, or type — write its signature/shape first: the route and
   its request/response types, the function name and params/return, the component
   props, the schema fields with their types and constraints. Bodies come later;
   getting the interfaces right first is what prevents mid-build rework.
3. **Control & data flow.** Trace the path through the change: what calls what,
   where data enters and is validated, where it's persisted, what the
   server-side visibility/tenancy rules are. Name the non-obvious rules the
   blueprint set (snapshot-vs-live, soft-delete, audit).
4. **Ordered build steps, with parallelism flagged.** The steps in the order
   they'll be built — usually schema → API → UI → tests, kept vertical so the app
   stays runnable. Flag which steps are independent (could be done in parallel /
   in either order) versus which strictly depend on an earlier one.
5. **Test plan.** Which tests prove which acceptance criteria (one per AC), the
   one E2E if there's a UI flow, and what the smoke check exercises. This is the
   Phase 4 verification, pre-decided so it isn't an afterthought.

## Template

```markdown
# WO-<id> — Implementation plan

## Files
**Schema**
- `lib/db/schema.ts` (edit) — add `isActive` boolean to existing `Service` model
**API**
- `app/api/services/[id]/route.ts` (edit) — PATCH handler to toggle `isActive`
**UI**
- `app/services/ServiceList.tsx` (edit) — filter out inactive in the open-case dropdown
- `app/services/ServiceRow.tsx` (new) — row with the deactivate control
**Tests**
- `app/api/services/__tests__/deactivate.test.ts` (new)
- `e2e/services.spec.ts` (edit)

## Signatures & interfaces
- `PATCH /api/services/:id` — body `{ isActive: boolean }` → `200 { service: Service }`, `403` if not admin
- `ServiceRow({ service, onToggle }: { service: Service; onToggle: (id: string, active: boolean) => void })`
- schema: `Service.isActive boolean @default(true)`

## Control & data flow
Admin clicks deactivate → PATCH → handler checks role (server-side) → updates
`isActive` → list re-fetches → dropdown filters `where isActive`. Visibility rule:
inactive services stay visible in the *admin* list, hidden only in the case-open
dropdown.

## Steps (build order)
1. Schema: add `isActive`, generate migration. (blocks 2–4)
2. API: PATCH handler + role check.  ⟂ parallel with 3
3. UI: ServiceRow + deactivate control.  ⟂ parallel with 2
4. UI: filter dropdown by `isActive`. (depends on 1)
5. Tests: integration for PATCH + role; E2E for the deactivate→dropdown journey.

## Test plan
- AC-1 (admin can deactivate) → integration test on PATCH
- AC-2 (non-admin cannot) → integration test asserting 403
- AC-3 (inactive hidden in dropdown) → E2E `services.spec.ts`
- Smoke: run app, deactivate a service, open a case, confirm it's gone
```

Scale the plan to the work — a one-file change doesn't need five sections, but it
still names the file, the signature, and the test. The point is that nothing in
the build is a surprise: the interfaces, the order, and the proof are all decided
before the first body is written.
