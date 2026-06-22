# Work order template + worked example

Each work order is its own file under its slice inside the plan folder
`.orbit/<plan-slug>/slices/<NN>-<slug>/` (see `references/orbit-workspace.md`).
The header below is a per-slice summary you also drop into the plan's `index.md`
so the set is readable in dependency order.

**IDs are global and zero-padded.** Continue the project's sequence from
`Next work-order ID` in `.orbit/index.md` — don't restart at 1 for a new slice.
The numbers below (`WO-001`…) are illustrative of a project's *first* slice; a
later slice keeps counting up (`WO-0014`, `WO-0015`…).

---

## Per-slice summary (also goes in index.md)

```markdown
# Work Orders — <REQ-id>: <Requirement name>

**Source:** <Blueprint name> · Slice <N> · <REQ-id>
**Prepared by:** 99Labs / Orbit
**Decomposition:** <count> work orders (WO-<first>…WO-<last>)
**Slice points:** <slice total> (WOs below sum to this)
**Umbrella branch:** `slice/<NN>-<slug>` (from main; each WO branch merges here)

## Decomposition map
1. WO-<first> — <title>  · <n> pts   (Depends on: None)
2. WO-<first+1> — <title>  · <n> pts (Depends on: WO-<first>)
3. WO-<first+2> — <title>  · <n> pts (Depends on: WO-<first>)
...
(sum = slice points)
```

The map lets the Planner (and the user) see the shape and dependency order at a
glance before reading the detail.

---

## Work order skeleton

```markdown
## WO-<NN> — <Imperative title>

- **Requirement:** <REQ-id> — <slice/feature it implements>
- **Phase:** <N>
- **Points:** <n>   (share of the slice estimate; WOs sum to the slice)
- **Branch:** `wo/<WO-id>-<slug>` → `slice/<NN>-<slug>`   (feature → slice umbrella)
- **Assignee:** <name or "Unassigned">
- **Depends on:** <WO ids, or "None">
- **Unblocks:** <WO ids, or "—">

### Context & reasoning
<Orientation for the coding agent: the user-facing goal this serves, where it
sits in the product and data model, the key design decisions and constraints,
and any non-obvious rules it must honor. Written for a smart colleague who just
joined — enough that the agent makes good calls on the details you didn't spell
out.>

### Scope — what's included
<Concrete deliverables — components, endpoints, schema, behaviors — named
against real files/paths. End with an explicit "Out of scope for this WO:" line
so the agent doesn't drift into neighboring work.>

### Acceptance criteria
- [ ] <observable, demonstrable condition>
- [ ] <…>

### Validation & Definition of Done
<Tests to write/run mapped to the criteria (unit + integration; a Playwright
E2E on the critical journey when there's a UI flow; smoke check). The DoD gate:
green suite, no regressions, migration applies. And the escalation rule — stop
and ask the human if tests won't pass, access/secrets are missing, or before a
destructive action. Scale to the work (schema-only ≈ migration + seed
assertion). See references/validation-protocol.md.>
```

---

## Worked example (decomposing Stamp Slice 1 — Foundation)

This shows the intended granularity and voice. One slice → several vertical,
independently verifiable work orders, sequenced by dependency.

```markdown
# Work Orders — REQ-FND-001: Foundation (Services + Case Opening)

**Source:** Stamp Blueprint · Slice 1 · REQ-FND-001
**Prepared by:** 99Labs / Orbit
**Decomposition:** 4 work orders
**Slice points:** 38 (WOs below sum to this)
**Umbrella branch:** `slice/01-foundation` (from main; each WO branch merges here)

## Decomposition map
1. WO-001 — Scaffold app + Clerk auth with Admin/Member roles · 12 pts  (Depends on: None)
2. WO-002 — V1 database schema with snapshot rule              ·  8 pts  (Depends on: WO-001)
3. WO-003 — Services configuration CRUD (Admin)               · 10 pts  (Depends on: WO-002)
4. WO-004 — Case-open flow with service snapshot              ·  8 pts  (Depends on: WO-002, WO-003)
(sum = 38 pts = slice estimate)

## WO-001 — Scaffold app + Clerk auth with Admin/Member roles

- **Requirement:** REQ-FND-001 — Foundation
- **Phase:** 1
- **Points:** 12
- **Branch:** `wo/WO-001-scaffold-auth` → `slice/01-foundation`
- **Assignee:** Unassigned
- **Depends on:** None
- **Unblocks:** WO-002, WO-003, WO-004

### Context & reasoning
Every other work order needs a running app behind authentication with a role on
the logged-in user, because visibility rules (Admin sees everything, Member
sees only their own cases) are enforced from the first feature onward. The
blueprint chose Clerk for this B2C build; roles live in our DB (not only in the
auth provider) so the server can authorize requests. Get this thin but
correct — it's the spine.

### Scope — what's included
- Next.js (App Router) app with a Stamp-styled login screen at `/`
- Clerk wired into the app (middleware + provider); authenticated requests resolve the user
- A `users` row per authenticated user with a `role` enum (`admin` | `member`)
- A server helper that resolves the current user + role for route handlers / server actions
- Navigation shell that shows all items for Admin, a reduced set for Member
- Files: `middleware.ts`, `lib/auth.ts`, `lib/db/schema.ts` (users table only),
  `app/(auth)/` for the login route
- Out of scope for this WO: services, clients, cases, any CRUD beyond users

### Acceptance criteria
- [ ] Visiting `/` unauthenticated shows the login screen
- [ ] After login, a `users` row exists with the correct role
- [ ] An Admin and a Member see different navigation
- [ ] A request to a role-protected test route is rejected for the wrong role

### Validation & Definition of Done
- Integration tests: a protected route handler returns 200 for Admin, 403 for
  Member; an unauthenticated request is redirected to login
- Unit test: the role-resolution helper maps an authenticated user to the right role
- E2E (Playwright) on the critical journey: visit `/` unauthenticated → log in →
  land authenticated with role-correct navigation
- Smoke: run the app, log in as each role, confirm nav differences
- DoD: full suite green, users migration applies cleanly forward, no secrets hardcoded
- Escalate: if the auth provider keys aren't available, or Clerk's test users
  can't be created, stop and ask the human — don't stub auth to force a pass

## WO-002 — V1 database schema with snapshot rule

- **Requirement:** REQ-FND-001 — Foundation
- **Phase:** 1
- **Points:** 8
- **Branch:** `wo/WO-002-v1-schema` → `slice/01-foundation`
- **Assignee:** Unassigned
- **Depends on:** WO-001
- **Unblocks:** WO-003, WO-004

### Context & reasoning
The schema must support the core rule that a case is a point-in-time copy of a
service, not a live reference: when staff open a case it gets its own stages,
checklist items, and SLAs copied from the service as it was at that moment, so
later edits to the service never mutate open cases. Modeling this as separate
`case_stages` / `case_checklist_items` tables (rather than FKs back to the
service) is what makes that guarantee structural instead of a convention.

### Scope — what's included
- Drizzle tables in `lib/db/schema.ts`: `services`, `service_stages`,
  `service_checklist_items`, `clients`, `cases`, `case_stages`,
  `case_checklist_items`, with relations and an `active` flag on services
- `case_stages` / `case_checklist_items` carry copied values (no live FK to the
  service definition); `cases` references the service only for provenance
- Out of scope for this WO: any API or UI; just schema + migration

### Acceptance criteria
- [ ] All tables apply cleanly via the schema migration
- [ ] A case's stages can exist independently of later service edits (modeled, not wired yet)
- [ ] Client table has the full field set from the blueprint data model

### Validation & Definition of Done
- Schema-only work order — no E2E needed; verify by migration + a seed assertion
- Run the migration against a scratch DB; confirm it applies forward with no errors
- Seed script: create a service, open a case copying it, edit the service, then
  assert the case's copied stages/SLAs are unchanged (proves the snapshot rule)
- DoD: migration clean, seed assertion passes, indexes present on the columns
  the later slices filter/join on
- Escalate: before running the migration against any shared/real database, stop
  and confirm with the human
```

The remaining work orders (WO-003 Services CRUD, WO-004 Case-open flow) follow the
same shape, each naming its `app/api/.../route.ts` handlers (or server actions)
and its own acceptance and test plans. Aim for this resolution throughout.
