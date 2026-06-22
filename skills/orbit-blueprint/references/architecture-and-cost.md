# Architecture, schema & cost playbook (Orbit stack)

Pull from this when shaping a blueprint. **Apply adaptively** — a small CRUD app
doesn't need a topology diagram or a multi-tenancy decision; a B2B platform with
background jobs and file handling does. Include a section when the project's
scale or complexity earns it, and keep simple builds light.

Whatever you decide here, **state it in the blueprint header** — these decisions
are the ones that must inherit into every slice and work order, because they're
expensive or impossible to retrofit and a builder can't infer them from a
feature description.

## Architecture decisions to make explicit (when they matter)

- **Topology.** Default is a single Next.js full-stack app on Render. Split a
  separate Node.js service only when the backend is heavy or shared across
  clients; add a Python service for data/AI/ML. Say which and why — every extra
  service is extra cost and ops.
- **Compute shape on Render.** Web service(s), background worker(s), cron jobs.
  Right-size instances and note expected always-on vs. bursty load. Prefer one
  well-utilized service over several idle ones.
- **Background work.** Where jobs run (Render cron or a worker) and the fact
  that they must be idempotent. Daily SLA/reminder sweeps, emails, and data
  jobs live here.
- **Auth provider.** WorkOS / Clerk / BetterAuth, chosen by client type — also a
  cost lever (below).
- **File handling.** R2 with private signed URLs; size limits, allowed types,
  and whether uploads stream through the server or go direct-to-bucket.
- **Caching & data fetching.** Next.js server components / route handlers, the
  revalidation strategy, and where a cache avoids repeated DB or third-party
  hits.
- **Secrets & environments.** What each environment needs; nothing hardcoded.
- **Observability.** Logging and error-tracking expectations for production.

## Database schema concerns to design up front

- **Relations & integrity.** Model the nouns and their FKs; use constraints and
  enums so invalid states are unrepresentable.
- **Indexing.** Index the columns you filter, sort, or join on (status, owner,
  dates, foreign keys). Missing indexes are the most common silent performance
  and cost problem as data grows.
- **Snapshot vs. live reference.** When an entity must freeze config at creation
  (a case copies a service's stages/SLAs at open time), model copied tables, not
  live FKs — and say so.
- **Soft deletes + audit trails.** `deleted_at` / reason capture and transition
  logs (timestamp + acting user) for anything auditable.
- **Multi-tenancy.** If multiple clients/orgs share the app, decide the
  isolation model (org_id scoping vs. separate schemas) early — retrofitting it
  is painful.
- **Migrations.** Forward-only, reviewed, applied through the ORM (Drizzle /
  Prisma). Never hand-edit production data without a migration.
- **Pagination by default** on any list that can grow.

## Cost guardrails (prevent surprises before they ship)

- **R2 has no egress fees** — a real advantage over S3 for download-heavy
  products. Prefer it unless the client mandates the AWS ecosystem.
- **Right-size Render.** Start small, scale on evidence, kill idle services,
  consolidate low-traffic ones rather than running many.
- **Connection pooling.** Postgres + serverless/edge can exhaust connections;
  use a pooler (PgBouncer / the platform's pooled URL). A classic cause of both
  outages and over-provisioning.
- **Avoid N+1 queries and unbounded lists.** Paginate, batch, and index — these
  drive both latency and the compute bill.
- **Auth cost.** Clerk and WorkOS price per active user; for cost-sensitive or
  high-volume consumer apps, self-hosted BetterAuth can be dramatically cheaper.
  Factor this into the auth choice, not just developer convenience.
- **Background jobs.** Idempotent and bounded, so a retry storm can't run up
  cost. Don't poll when an event will do.
- **Storage/data hygiene.** Lifecycle old files, don't store what you can
  recompute, watch large media.

State the relevant cost decisions in the blueprint so each work order builds
with them in mind, rather than the team discovering them on the Render or auth
bill.
