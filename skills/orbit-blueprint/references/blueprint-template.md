# Blueprint template + worked example

Use this exact ordering. The Blueprint is one markdown file: a PRD-style header
followed by numbered vertical slices.

---

## Part 1 — Blueprint header (the PRD half)

```markdown
# <Product Name> — Blueprint

**Client:** <company>  ·  **Prepared by:** 99Labs / Orbit  ·  **Date:** <date>

## Overview
<2–4 sentences: what the product is and the outcome it drives for the client.>

## Problem & goals
- **Problem:** <who feels what pain today>
- **Goal:** <the primary outcome that defines success>
- **Secondary goals:** <if any>

## Users & roles
| Role | Can do | Cannot do / sees only |
|---|---|---|
| <Admin> | <…> | <…> |
| <Member> | <…> | <only their own …> |

## Success metrics
- <observable signal the product is working, e.g. "SLA-overdue cases visible and trending down">

## Tech stack
<Default Orbit stack unless noted — Next.js (App Router), Node.js for separate
services, Python for data/AI/ML, PostgreSQL, Cloudflare R2, deployed on Render.
Name the chosen auth provider (WorkOS / Clerk / BetterAuth) and the reason, and
call out any layer that differs from the defaults (Angular, Laravel, MySQL, S3).>

## Data model & schema concerns
<The core entities and their key relationships — the nouns and how they connect
(a short list or compact table). When it matters, also call out the schema
decisions that are costly to retrofit: indexing on filtered/sorted/joined
columns, enums/constraints, snapshot-vs-live tables, soft-delete + audit fields,
multi-tenancy isolation (org_id scoping vs. separate schemas), and pagination on
growable lists. Per-slice column detail still lives in the slices.

**In an existing repo, ground this in the real schema (see Phase 0) and present
it as a diff, not a greenfield design:**
- *Existing models reused/touched:* <name the real models from schema.prisma /
  Drizzle / etc., with their current shape where relevant>
- *Models to extend:* <existing model → fields/relations added, shown against
  current shape>
- *New models:* <only entities nothing existing covers>
- *Conflicts / migrations:* <any proposal that diverges from the current schema,
  named explicitly with the reconciliation — adapt to existing or a deliberate migration>

## Architecture & infrastructure  *(include when scale/complexity warrants)*
<Topology (single Next.js app vs. a split Node/Python service and why), Render
compute shape (web / worker / cron, right-sized), background-job strategy
(idempotent), file handling (R2 + signed URLs), caching/data-fetching, and
secrets/observability expectations. Keep light for simple builds.>

## Cost guardrails  *(include when there are real cost levers)*
<The decisions that prevent bill surprises: R2 (no egress) vs. S3, right-sized
and consolidated Render services, Postgres connection pooling, pagination /
no-N+1, the auth-cost tradeoff (per-MAU Clerk/WorkOS vs. self-hosted
BetterAuth), and bounded/idempotent jobs. Name the ones that apply.>

## Validation & Definition of Done
<The standard every slice inherits: a slice is done only when tests prove it —
unit + integration on the acceptance criteria, a Playwright E2E on the critical
journey, a green suite, and a smoke check. The builder escalates to a human when
tests won't pass, access/secrets are missing, or before a destructive action,
rather than faking a pass. See the work orders for the per-task test plans.>

## Non-goals (V1)
- <things explicitly out of scope for the whole V1, parked for later>

## Estimate (Orbit points)
<Bottom-up total = sum of slice points, the committed baseline budget. Points
only. Note key modifiers applied.>

| Slice | Points |
|-------|--------|
| 01 <Foundation> | <n> |
| 02 <…> | <n> |
| **Total (baseline)** | **<sum>** |

## Slice map
1. <Slice 1 — Foundation>  (<n> pts)
2. <Slice 2 — …>  (<n> pts)
3. <…>
```

---

## Part 2 — Slices (the spec half)

Each slice uses this skeleton. Keep slices **vertical** (UI + API + DB together)
so each ends in something demo-able.

```markdown
## #N - <Product> Slice N — <Short Name>

**What & Why**
<1–3 sentences.>

**Done looks like**
* <user-facing, observable acceptance criteria>
* <…>

**Out of scope**
* <deferred item> (Slice <M>)

**Steps**
1. <build-ordered technical steps, naming real files where possible>
2. <…>

**Relevant files**
* <path/from/orbit-stack.md>

**Dependencies**
<Slice N−1, or "None">
```

---

## Worked example (abridged, from a real Orbit build)

This shows the intended voice and granularity. Note how **Done looks like** is
user-facing, **Steps** is builder-facing, **Out of scope** points forward, and
the Foundation slice carries the scaffold + auth + schema + core config.

```markdown
## #1 - Stamp Slice 1 — Foundation

**What & Why**
Bootstrap the app with the full-stack scaffold, authentication, database
schema, and the two core configuration modules: Services and Case opening.
This is the operational backbone every other slice depends on.

**Done looks like**
* The app loads at / and shows a login screen styled for Stamp
* Admin and Member roles work: Admin sees all navigation, Member only their cases
* Admin can create/edit/activate a Service with ordered stages and a per-stage checklist
* Staff can open a case: pick a client + active service; the case receives a
  snapshot copy of the service's stages, checklist, and SLAs at creation time
* All data persists to PostgreSQL via Drizzle ORM

**Out of scope**
* Stage advancement and case state transitions (Slice 2)
* Document uploads to R2 (Slice 3)
* SLA alerts and email notifications (Slice 4)

**Steps**
1. Scaffold the Next.js (App Router) app; set up auth (Clerk for this B2C
   build) with Admin/Member roles stored in the database
2. Design and push the V1 schema (users, services, service_stages, clients,
   cases, case_stages…); enforce the snapshot rule (case copies from service at
   open time, not a live reference)
3. Add route handlers / server actions for services/clients/cases/users CRUD,
   authorized server-side by role
4. Build the Services config UI (Admin only) with inline stage + checklist editor
5. Build the case-open flow: select/create client, pick active service, assign
   responsible; backend copies the service snapshot into the case

**Relevant files**
* app/ (routes + pages)
* app/api/services/route.ts, app/api/cases/route.ts (and sibling resources)
* lib/db/schema.ts
* lib/auth (provider config + role middleware)

**Dependencies**
None — this is the foundation.

## #2 - Stamp Slice 2 — Case Operations & Dashboard

**What & Why**
The day-to-day layer on top of the foundation: advancing stages, managing case
states, and the dashboard that gives staff filters, SLA indicators, and expiry
warnings.

**Done looks like**
* A case detail page shows the current stage, full stage history, and checklist status
* Responsible or Admin can advance a case; each transition logs timestamp + user
* Case states (Active/Paused/Completed/Cancelled) work; Paused suspends SLA tracking
* Dashboard filters cases by stage, state, responsible, service, and expiry window
* SLA-overdue indicator shows on cases past their stage SLA

**Out of scope**
* Document uploads (Slice 3)
* Email notifications (Slice 4)

**Steps**
1. Stage-advance endpoint: records transition log, resets SLA clock, returns updated case
2. Case state endpoints: pause/resume/complete/cancel with SLA-freeze semantics
3. Dashboard endpoint: paginated cases + aggregate metrics, role-scoped
4. Case detail page with stage timeline, checklist, and action buttons
5. Dashboard page with filters, overdue badges, and the metrics strip

**Relevant files**
* app/api/cases/[id]/advance/route.ts (and state-change handlers)
* lib/db/schema.ts
* app/cases/[id]/page.tsx (case detail)
* app/dashboard/page.tsx

**Dependencies**
Slice 1 — Foundation.
```

The real document continues with further slices (documents, automation, B2B
entities). Aim for that same shape and resolution throughout.
