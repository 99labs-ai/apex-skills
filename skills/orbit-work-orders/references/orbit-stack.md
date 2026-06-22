# Orbit / 99Labs default stack

Reference these defaults in work orders so the coding agent knows where code
goes. Assume them unless the client or blueprint dictates otherwise; whatever
the blueprint chose for a layer, use that and name the real paths.

| Layer | Default | Alternative — when |
|---|---|---|
| Frontend / Full-stack | **Next.js** (App Router) | **Angular** — enterprise client mandate, or a large team wanting opinionated structure |
| Backend / Services | **Node.js** | **Laravel** — admin/CRUD-heavy, tight timeline, or a PHP-native client team |
| Data / AI / ML | **Python** | — |
| Authentication | **Chosen by client type** | **WorkOS** (B2B / enterprise SSO) · **Clerk** (B2C / speed) · **BetterAuth** (self-hosted / cost control) |
| Database | **PostgreSQL** | **MySQL** — only on a client constraint |
| Storage | **Cloudflare R2** | **AWS S3** — client / ecosystem requirement |
| Deployment | **Render** | — |

## Typical paths (Next.js full-stack — adapt to the real repo)

- `app/` — routes and pages (React Server Components by default)
- `app/api/<resource>/route.ts` — route handlers (the HTTP API), or server actions for mutations
- `lib/db/schema.ts` — database schema (Drizzle default ORM; Prisma if the client prefers it)
- `lib/db/` — queries / data-access helpers
- `components/` — shared UI
- Separate **Node.js** service (when split out): its own app with `src/routes/`, `src/services/`
- **Python** service (data / AI / ML): its own app over HTTP or run as jobs
- Deploys target **Render**

## Conventions to encode in work orders

- **Type-safe data access:** schema defined once (Drizzle / Prisma), inferred
  types shared into the app; when a work order adds a separate Node/Python
  service endpoint, define the contract explicitly (OpenAPI or shared types) so
  the frontend gets typed calls.
- **Auth chosen per client, enforced server-side.** The blueprint names the
  provider (WorkOS / Clerk / BetterAuth); roles live in the DB and route
  handlers / server actions authorize every request — visibility rules are not
  UI-only.
- **Snapshot vs. live reference:** when an entity freezes config at creation,
  say so in Context — agents get this wrong if it's implicit.
- **Soft deletes + audit trails** over hard deletes for auditable data.
- **Email & scheduled jobs are app-level:** a transactional provider (e.g.
  Resend) for outbound email, a scheduled/cron mechanism for daily jobs; jobs
  must be idempotent.
