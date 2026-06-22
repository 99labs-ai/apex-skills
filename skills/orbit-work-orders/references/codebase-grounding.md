# Grounding in the existing codebase (brownfield)

The single most important rule when a skill runs inside an existing repository:
**the code is the source of truth — not the conversation, not `CLAUDE.md`, not
memory, not the interview.** Those are hints. They are routinely stale,
partial, or describe intent rather than what's actually in the schema. A data
model or work order drafted from hints alone *will* collide with reality:
proposing a model that already exists, duplicating a field, or contradicting an
established pattern.

So before drafting any data model, architecture, or schema-touching work order
in a brownfield repo, **read what actually exists.** This is not optional, and
it is not satisfied by reading `CLAUDE.md` — that file can mention "Documents
have an approval workflow" while saying nothing about the existing `Attachment`
shape. Only the schema files tell you that.

## Step 1 — Greenfield vs. brownfield
If there's no repo or code yet (a net-new product), draft from the interview as
normal. If you are operating inside an existing repository, do the grounding
below *before* proposing data-model or schema changes.

## Step 2 — Find and read the schema source of truth
Locate the real schema before proposing changes to it. By stack:
- **Prisma:** `schema.prisma` (often `prisma/schema.prisma`) — read every
  `model`, its fields, relations, and enums; also scan `prisma/migrations/`.
- **Drizzle:** `lib/db/schema.ts` / `src/db/schema*.ts` (or a `schema/` dir) and
  the `drizzle/` migrations folder.
- **TypeORM / Sequelize:** the entity/model files (`*.entity.ts`, `models/`).
- **Django:** each app's `models.py` plus `migrations/`.
- **Rails / ActiveRecord:** `db/schema.rb` or `db/structure.sql`.
- **Raw SQL:** the `migrations/` directory — reconstruct the current state.

Use search to find them (files named `schema.prisma`, `schema.ts`, `models.py`,
`schema.rb`, or a `migrations` directory). And before proposing any new model,
**grep the codebase for that name** to see whether it (or a near-equivalent)
already exists.

## Step 3 — Inventory what exists
Build a quick catalog: the existing models/tables, their key fields and
relations, the enums, the naming conventions (snake vs. camel, pluralization,
id strategy), and the established patterns for cross-cutting concerns.
**Specifically check whether the thing you're about to propose already exists in
some form** — attachments/documents, audit logs, soft-delete fields, polymorphic
associations, status enums, tenancy columns. With dozens of models present, a
new proposal is far more likely to overlap something than not.

## Step 4 — Design as a diff against reality
Frame every data-model proposal relative to what's there:
- **Reuse** an existing model when one already fits — don't invent a parallel one.
- **Extend** an existing model (add fields/relations), showing the current shape
  you're extending, rather than duplicating it.
- **Add** a genuinely new model only when nothing existing covers it.
- **Flag conflicts loudly and reconcile.** If a proposal contradicts the current
  schema — e.g. the repo already has an `Attachment` model wired to a document
  approval workflow, and you'd otherwise have suggested a fresh polymorphic
  `Attachment` with `entityType` + `entityId` — call it out, and either adapt to
  the existing shape or propose a deliberate, explained migration. Never silently
  design over what's there.

That `Attachment` example is the canonical failure this step exists to prevent:
reading `schema.prisma` first turns a silent collision into either reuse or a
scoped, intentional change.

## Step 5 — Carry the real names downstream
Once grounded, use the **actual** model, field, route, and file names in the
blueprint and work orders, so the coding agent edits the real files instead of
creating duplicates. When a work order touches the schema, it must name the
existing model and state precisely what is added or changed against its current
shape — and the migration must apply on top of the real schema, not a clean one.
