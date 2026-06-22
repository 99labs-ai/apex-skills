# Orbit / 99Labs default stack

Assume these defaults unless the client or blueprint dictates otherwise. Each
layer lists when to reach for an alternative — record the choice **and the
reason** in the blueprint header so the slices and work orders inherit it.

| Layer | Default | Alternative — when |
|---|---|---|
| Frontend / Full-stack | **Next.js** (App Router) | **Angular** — enterprise client mandate, or a large team wanting opinionated structure |
| Backend / Services | **Node.js** | **Laravel** — admin/CRUD-heavy, tight timeline, or a PHP-native client team |
| Data / AI / ML | **Python** | — |
| Authentication | **Chosen by client type** | **WorkOS** (B2B / enterprise SSO) · **Clerk** (B2C / speed) · **BetterAuth** (self-hosted / cost control) |
| Database | **PostgreSQL** | **MySQL** — only on a client constraint |
| Storage | **Cloudflare R2** | **AWS S3** — client / ecosystem requirement |
| Deployment | **Render** | — |

## Choosing authentication

There is no single default — pick by client profile and state the choice in the
blueprint:
- **WorkOS** — B2B / enterprise; SSO / SAML, directory sync
- **Clerk** — B2C, or when speed of setup matters most
- **BetterAuth** — self-hosted or cost-sensitive; keeps auth in your own infra

Whichever is chosen, store the user's role in the app database and enforce
authorization server-side — never trust the client.

## Typical project shape (adapt to the real repo)

Default is a **Next.js full-stack app**. Split a separate **Node.js** service
out when the backend is heavy, shared across clients, or the team wants a clean
API boundary. **Python** handles data / AI / ML work, usually as its own
service or scheduled jobs.

Conventional paths for a Next.js (App Router) app — name the *real* ones in
work orders once the repo exists:
- `app/` — routes and pages (React Server Components by default)
- `app/api/<resource>/route.ts` — route handlers (the HTTP API), or server actions for mutations
- `lib/db/schema.ts` — database schema (Drizzle is the default ORM; Prisma if the client prefers it)
- `lib/db/` — queries / data-access helpers
- `components/` — shared UI
- Separate Node.js service (when split out): its own app with `src/routes/`, `src/services/`
- Python service (data/AI/ML): its own app exposed over HTTP or run as jobs

## Conventions to encode in slices / work orders

- **Type-safe data access end-to-end.** Define the DB schema once (Drizzle /
  Prisma) and share inferred types into the app. When a separate Node or Python
  service exists, define the API contract explicitly (e.g. an OpenAPI spec or
  shared types) so the frontend gets typed calls instead of guessing shapes.
- **Auth is chosen per client and enforced server-side.** Role lives in the DB;
  route handlers / server actions authorize every request. Role-scoped reads
  (e.g. a member sees only their own records) are enforced in the backend, not
  hidden in the UI.
- **Snapshot vs. live reference.** When an entity freezes config at creation
  (e.g. a case copies a service's stages/SLAs at open time), say so explicitly
  — it's a common source of bugs if left implicit.
- **Soft deletes + audit trails.** Prefer `deleted_at` / reason capture and
  transition logs (timestamp + acting user) over hard deletes for anything
  auditable.
- **Transactional email & scheduled jobs are app-level concerns**, not part of
  the core stack: use a transactional provider (e.g. Resend) for outbound email
  and a scheduled / cron mechanism for daily jobs (SLA checks, reminders), and
  make those jobs idempotent.
- **Deploys target Render** by default.
