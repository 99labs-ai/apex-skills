---
name: orbit-blueprint
description: >-
  Interview the user, then produce an "Orbit Blueprint" — a single markdown
  document that blends a product PRD with a technical build spec, broken into
  numbered vertical slices ready to hand to a builder. Use this whenever the
  user wants to plan, spec, scope, or write up a product 99Labs / Orbit is
  building for a client — including phrases like "blueprint", "spec this out",
  "write a PRD", "plan the build", "scope this product", "break this into
  slices", "turn this idea into a build plan", or when they paste a rough
  product idea and want it structured into something a dev (or coding agent)
  can execute. Trigger even if the user doesn't say the word "blueprint" but
  is clearly describing a new client product to be built.
---

# Orbit Blueprint

## What this produces

A single markdown file — the **Blueprint** — that a builder (a person or a
coding agent like Claude Code) can pick up and execute with minimal further
questions. It is deliberately a hybrid:

- The **PRD half** captures the *why* and the *what*: the client, the problem,
  the users and roles, goals, success criteria, and the overall data model.
- The **spec half** captures the *how*: the work broken into **vertical
  slices**, each independently shippable and demo-able, with concrete
  acceptance criteria, implementation steps, and the files likely touched.

The slice format is the heart of the document. Each slice answers: what are we
building, how do we know it's done, what's explicitly *not* in it, what are the
steps, what files does it touch, and what does it depend on.

Your job: **ground** in the existing codebase if there is one, **interview**
the user to gather everything the Blueprint needs, then **write** the document.
Do the interview adaptively — read what the user already gave you and only ask
about what's genuinely missing. Don't interrogate them with a fixed script.

## Phase 0 — Ground in the existing codebase (do this first in a brownfield repo)

If this Blueprint is for an existing repository, **read the real codebase before
you draft any data model or architecture** — most importantly the database
schema. This is the difference between proposing a design and proposing a design
that actually fits.

The trap to avoid: drafting the data model from the conversation, `CLAUDE.md`,
and memory. Those are hints — they describe intent, are often stale, and say
nothing reliable about the current schema. **The code is the source of truth.**
A model drafted from hints alone will collide with what's already there (e.g.
proposing a polymorphic `Attachment` with `entityType` + `entityId` when the
repo already has an `Attachment` model wired to a document approval workflow).

So, when a repo is present:
1. Find and read the schema source of truth (`schema.prisma`, Drizzle
   `schema.ts`, `models.py`, migrations…). Grep for any model name before
   proposing it.
2. Inventory the existing models, fields, enums, naming conventions, and the
   patterns already used for attachments, audit logs, soft-deletes, tenancy.
3. Design the data model **as a diff**: reuse what fits, extend (showing the
   current shape) rather than duplicate, add only genuinely-new models, and flag
   any conflict with the existing schema loudly instead of designing over it.

`references/codebase-grounding.md` is the full procedure (where each stack keeps
its schema, how to inventory, how to reconcile). Read it whenever you're in an
existing repo. If you cannot access the repo but one clearly exists, say so and
ask the user to point you at the schema rather than guessing its shape.

## Phase 1 — Interview (adaptive)

Before asking anything, read the conversation. The user may have already
pasted an idea, a PRD fragment, meeting notes, or an existing slice. Extract
everything you can first, then ask only for the gaps.

Use the `AskUserQuestion` tool for the gaps — grouped multiple-choice questions
are faster for the user than open-ended prose. Batch related questions; don't
drip them one at a time. When a choice is genuinely open (e.g. "what does this
product do"), ask in prose.

The information the Blueprint needs, organized by area. **Skip any area the
user has already covered.** Don't ask about the tech stack unless they signal
it differs from the Orbit defaults (see below) — assume the defaults and move on.

**Product context**
- Client / company the product is for, and a one-line description of the product
- The core problem it solves and who feels that problem today
- The primary outcome that defines success (what changes for the client when this ships)

**Users & roles**
- The roles that use the system (e.g. Admin, Member, Staff, end client) and
  what each can and cannot see or do — visibility/permission rules matter a lot
  and are easy to under-specify

**Scope & shape**
- The major entities/objects in the system (the nouns: clients, cases, invoices…)
- The main workflows (the verbs: open a case, advance a stage, send a reminder…)
- Hard non-goals — things that are explicitly out of V1, so they can be parked
  in "Out of scope" rather than silently assumed

**Slicing**
- How thin the client wants V1, and whether there's a known sequence
  (foundation first, then operations, then automation…). If unknown, you
  propose the slicing and let them react.

**Integrations & specifics**
- Any third-party services (payments, email, storage, auth, e-sign, etc.),
  scheduled/automated jobs, and notification requirements
- Any deadlines, demo dates, or constraints that affect sequencing

**Architecture, data & cost** (probe deeper when scale or complexity warrants —
skip for a simple CRUD app)
- Expected scale and load: how many users/records, always-on or bursty, any
  heavy data/AI/ML work that wants its own Python service
- Multi-tenancy: does one app serve multiple client orgs (drives the isolation
  model, which is expensive to retrofit)?
- File handling, background jobs, and anything with a per-user or per-usage
  cost (auth provider, storage egress, compute) — these are the levers that
  prevent bill surprises
- See `references/architecture-and-cost.md` for the full playbook of
  architecture, schema, and cost decisions to capture. The point of asking now
  is that these decisions inherit into every slice and work order.

Keep the interview tight. Once you can write a coherent Blueprint, stop asking
and offer to draft it. It's fine to draft with reasonable assumptions and flag
them inline as `> Assumption: …` for the user to correct — that's usually
faster than chasing every last detail.

## Orbit stack defaults

99Labs / Orbit builds client products on a consistent stack. **Assume these
unless the user says otherwise**, and write the Blueprint's "Relevant files" and
steps in their terms. The full stack and the canonical file paths are in
`references/orbit-stack.md` — read it before writing the spec half so the
"Steps" and "Relevant files" sections name real paths the builder will
recognize. In short: Next.js (App Router) for frontend/full-stack, Node.js for
separate services, Python for data/AI/ML, PostgreSQL, authentication chosen by
client type (WorkOS / Clerk / BetterAuth), Cloudflare R2 for files, deployed on
Render. Several layers have alternatives (Angular, Laravel, MySQL, S3) — the
stack reference says when each applies, and the blueprint should record which
was chosen and why.

If the user names a different stack, honor it — the Blueprint *structure* is
stack-agnostic; only the defaults are Orbit-specific.

## Estimate the work in Orbit points

Every Blueprint carries a realistic budget in **Orbit points** (1 point = $100
internally; `.orbit/` files are written in points only). Read
`references/estimation-rubric.md` and estimate **bottom-up**: size each slice
from the rubric, applying any modifiers, and commit **one** point number per
slice. The **project total is the sum of slice points** — that bottom-up total
is the committed **baseline budget**.

Two things make the estimate trustworthy: calibrate against the Catojisa
reference (real modules we built and charged — if a comparable slice is far off
those numbers, rethink it), and be realistic rather than optimistic, since the
baseline is what drift is later measured against. Note in each slice's reasoning
which rubric rows and modifiers you used, so the number is defensible.

The per-slice points go in the slice map, the total in the header, and the
budget block in `.orbit/index.md` (baseline = contracted = total at the start).
When slices are later decomposed, work-order points will sum back to the slice.

## Phase 2 — Write the Blueprint

Read `references/blueprint-template.md` for the exact structure and a worked
example before writing. The document has two parts in order:

1. **Blueprint header (the PRD half)** — overview, problem & goals, users &
   roles, success metrics, tech stack, data model, global non-goals, and a
   global **Validation & Definition of Done** standard that every slice
   inherits. This is prose and short lists, not slices.

   When scale or complexity warrants (see the interview), also include
   **Architecture & infrastructure**, a deeper **Data model & schema concerns**
   treatment, and **Cost guardrails** — drawn from
   `references/architecture-and-cost.md`. These are the decisions that are
   costly to retrofit and that a builder can't infer from feature text, so
   capturing them here is what lets them flow down into the work orders. For a
   genuinely simple build, keep these light or fold them into the data model —
   don't pad.

2. **The slices (the spec half)** — numbered vertical slices. Each slice uses
   exactly this skeleton, which mirrors how Orbit already writes them:

   ```
   #N - <Project> Slice N — <Short Name>

   What & Why
   <1–3 sentences: what this slice delivers and why it matters>

   Done looks like
   * <observable, user-facing acceptance criteria — what you can do when it ships>

   Out of scope
   * <what is explicitly deferred, ideally naming the slice that will cover it>

   Steps
   1. <concrete implementation steps, in build order>

   Dependencies
   <which earlier slice(s) must exist first, or "None">
   ```

   Note the orientation of each part:
   - **Done looks like** is written from the *user's* point of view — things a
     person can observe or do — not internal implementation. This is what makes
     a slice demo-able.
   - **Steps** is written from the *builder's* point of view — the technical
     moves, named against real files where possible.
   - **Out of scope** should point forward ("…(Slice 3)") so nothing feels
     dropped, just sequenced.
   - Keep slices **vertical**: each should cut through UI, API, and DB so it
     ships something usable, rather than "do all the database, then all the
     API". The first slice is almost always a Foundation slice (scaffold, auth,
     schema, the one or two core config modules everything else needs).

## Where the Blueprint lives — a named plan folder under `.orbit/`

Don't save the Blueprint as a loose file. It lives inside a **named plan folder**
under `.orbit/` at the root of the codebase (or the working folder if there's no
repo yet). `.orbit/` is a container — each project or feature gets its own
folder, and everything for that plan (blueprint, slices, work orders,
change-orders, index) lives inside it. `references/orbit-workspace.md` defines
the layout; follow it.

First, pick the plan-folder name (kebab-case slug): for an **empty-codebase
init**, name it after the **project**; for a **feature/project in an existing
codebase**, name it after that **feature**. If it's unclear, ask the user what to
call it rather than guessing. Call this `<plan-slug>`.

Concretely, when you finish the Blueprint:
- If `.orbit/<plan-slug>/` doesn't exist, create it with `README.md`,
  `blueprint.md`, and `index.md`. If it exists, **read it first** and update in
  place — it already holds this plan's slices and ID registries. Leave any other
  plan folders under `.orbit/` untouched.
- Write the PRD half + slice map to `.orbit/<plan-slug>/blueprint.md`.
- Write each slice to `.orbit/<plan-slug>/slices/<NN>-<slug>/slice.md` (one
  folder per slice; work orders will later be added alongside it).
- Create/update `.orbit/<plan-slug>/index.md` — the manifest listing every slice
  in order with status (`planned` to start) and **its point estimate**, the
  per-plan ID registries (`Next work-order ID: WO-001`, `Next change-order ID:
  CO-001`), and the **Budget block** in points: `Baseline`, `Contracted`, and
  `Allocated` all set to the project total at the start, `Drift: 0`.

These are reference files the agent maintains over time, not write-once outputs:
when scope changes or a slice is added, update `blueprint.md` and `index.md`
together. If the plan already exists, also **read `.orbit/change-orders/`** —
those records (added/removed/modified scope, with carry-forward notes) are
binding context for how the blueprint has evolved; honor them rather than
reverting to the original. A material scope change after work orders exist is
recorded as a change order (see the work-orders skill / `change-orders.md`).
Then present `.orbit/<plan-slug>/blueprint.md` (and the index) to the user.

## Guidance on quality

The Blueprint earns its keep by removing ambiguity for whoever builds it.
A few things that consistently make them better:

- **Right-size the slices.** A slice should be a few days to ~two weeks of
  work and end in something you could demo. If a slice's "Done looks like" has
  ten unrelated bullets, it's two slices. If three slices each have one bullet,
  they're one.
- **Make "Done looks like" testable.** "Admin can deactivate a service and it
  stops appearing in the case-open dropdown" beats "service management works."
- **Sequence by dependency, not by layer.** Foundation → core operations →
  automation/integrations → secondary entities is a common and reliable order.
- **Name the snapshot/consistency rules explicitly** when they exist (e.g. "the
  case copies the service's stages at open time, not a live reference") — these
  are exactly the details a builder gets wrong if left implicit.
- **Surface assumptions** rather than hiding them. A flagged assumption the
  user can veto is worth more than a confident guess.
- **In an existing repo, the schema is the source of truth — read it.** Never
  draft the data model from the conversation or `CLAUDE.md` alone when real
  schema files exist; a proposal that collides with the current models is worse
  than no proposal. Ground first (Phase 0), then design as a diff.
- **Capture the costly-to-change decisions** (architecture, multi-tenancy,
  schema shape, the cost levers) in the header so every slice and work order
  inherits them. A wrong infra or schema choice discovered in Slice 4 is far
  more expensive than one named in the blueprint.
- **Make the estimate add up and stay realistic.** Slice points sum to the
  project total; calibrate against the Catojisa reference rather than guessing
  low. The baseline is what every later point of drift is judged against, so an
  optimistic estimate just turns into invisible internal cost down the line.
- **Hold every slice to the Validation & Definition of Done standard** (see
  `references/validation-protocol.md`): a slice isn't done until tests prove it
  works, and the builder escalates to a human when blocked rather than faking a
  pass. The work-orders skill turns this standard into concrete tests per work
  order — the blueprint just sets the expectation.
