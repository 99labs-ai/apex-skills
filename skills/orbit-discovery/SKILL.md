---
name: orbit-discovery
description: >-
  Turn raw client input — meeting transcripts, call notes, email threads, a rough
  pitch, competitor screenshots — into a structured Requirements brief that feeds
  an Orbit Blueprint: product context (client, problem, users, goals, non-goals)
  plus numbered requirements (REQ-<PREFIX>-NNN) each with testable acceptance
  criteria (AC-<PREFIX>-NNN.N), and a gap analysis of what's still unanswered. Use
  this at the front of the pipeline, before blueprinting — including "turn these
  notes into requirements", "synthesize this call", "what are the requirements
  here", "we just had a discovery call", "draft requirements from this thread", or
  when the user dumps raw client material and wants it structured. Companion to
  orbit-blueprint: discovery produces the requirements; the blueprint designs the
  build from them.
---

# Orbit Discovery

## What this produces

A **Requirements brief** — the structured front end of the Orbit pipeline. It
takes the messy raw material of a client engagement (a transcript, a pile of
notes, an email thread, a half-formed idea) and turns it into:

- **Product context** — the client, the problem, who has it, the users and roles,
  the goals and success metrics, the constraints, and the explicit non-goals.
- **Numbered requirements** — each a discrete capability the product must have,
  with an ID (`REQ-<PREFIX>-NNN`) and **testable acceptance criteria**
  (`AC-<PREFIX>-NNN.N`). This is the "what must be true" list, separate from any
  decision about how to build it.
- **A gap analysis** — what's missing, ambiguous, or contradictory in the source
  material, framed as open questions to resolve before (or during) blueprinting.

This maps to the **Requirement tier** of the Apex hierarchy (Project → Requirement
→ Blueprint → Work Order). Discovery owns the top: it produces the requirements
that orbit-blueprint then designs a build for. The division of labor matters —
**discovery captures intent; the blueprint makes technical decisions.** Keep
requirements free of implementation ("the system shall let an admin deactivate a
service"), and leave the *how* (schema, stack, slices) to the blueprint.

## Phase 1 — Gather the raw material

Pull together everything the discovery is based on, from whatever the user has:

- **Pasted notes, a pitch, or a doc** — the most common input. Read it whole.
- **Meeting transcripts / recordings** — if a notes or meeting connector is
  available (e.g. Granola, Circleback) and the user points at a call, pull the
  transcript rather than asking them to paste it. Read it for what the client
  asked for, the constraints they mentioned, and the things they ruled out.
- **Email / message threads** — if a mail connector is available and the
  requirements live in a thread, pull and read it.
- **Screenshots / references** — competitor apps, sketches, existing tools the
  client likes. Read images natively; they often carry requirements that were
  never written down ("make it work like *this*").
- **An existing tracker** — if there are already issues/specs in Linear/Jira and a
  connector is available, fold them in.

Read it all first. The job is synthesis, not interrogation — extract everything
the source already contains before asking the user for anything.

## Phase 2 — Synthesize the product context and requirements

From the raw material, draft the two halves of the brief.

**Product context** — the framing every requirement inherits: the client and a
one-line product description; the core problem and who feels it; the user roles
and what each can do/see (visibility rules are easy to miss and matter a lot); the
primary outcome that defines success; hard constraints (deadlines, budget,
integrations, compliance); and explicit non-goals.

**Requirements** — decompose the intent into discrete, numbered requirements.
Each is a single capability stated as *what must be true*, with acceptance
criteria that are **observable and testable**. Use the ID scheme so they're
referenceable downstream:

- Pick a short uppercase `PREFIX` for the project/area (e.g. `CASE`, `BILL`).
- Number requirements `REQ-<PREFIX>-001`, `-002`… and their acceptance criteria
  `AC-<PREFIX>-001.1`, `.2`… These IDs flow into the blueprint and, eventually,
  into work-order *Validation & Definition of Done*, so a test traces back to the
  requirement it proves. `references/requirements-template.md` has the exact shape
  and a worked example.

Write acceptance criteria the way a tester would: "An admin can deactivate a
service and it stops appearing in the case-open dropdown" — not "service
management works". A requirement whose criteria you couldn't write a test for is
still too vague; tighten it or flag it as an open question.

## Phase 3 — Gap analysis (the part that earns its keep)

Raw client material is always incomplete. The discovery's real value is naming
what's *not* settled, so it surfaces now rather than mid-build. Produce an **Open
Questions** list covering:

- **Missing requirements** — areas the product clearly needs but nobody specified
  (auth? permissions? what happens on the empty/error states?).
- **Ambiguities** — a requirement that could be read two ways; pick the more
  likely reading, state it as an assumption, and flag it.
- **Contradictions** — places where the notes disagree with each other or with a
  constraint.
- **Decisions deferred to the blueprint** — anything that's really a *how*
  (scale, tenancy, stack) gets noted as "for the blueprint", not answered here.

Use the `AskUserQuestion` tool for the few questions that genuinely block a
sensible requirements set — batch them, multiple-choice where you can. For the
rest, record them as open questions in the brief rather than stalling. A flagged
assumption the user can veto beats a confident guess.

## Where the brief lives — the Requirement tier of the plan

The brief is the start of a plan folder. Decide the plan-folder name first
(project name for a new product; feature name for a feature in an existing
codebase) — call it `<plan-slug>` — exactly as orbit-blueprint does, since the
blueprint will extend this same folder. See `references/requirements-template.md`
and the workspace layout the blueprint references.

- If `.orbit/<plan-slug>/` doesn't exist, create it and write the brief to
  `.orbit/<plan-slug>/requirements.md`.
- If it exists (a later discovery round, or new requirements for a running plan),
  **read it first** and extend it — append new `REQ-<PREFIX>-NNN` continuing the
  sequence, never renumbering existing ones, since the blueprint and any work
  orders already reference them.

Then present the brief and **offer to hand off to orbit-blueprint**, which reads
`requirements.md` as the input to its interview and design — it won't need to
re-ask what discovery already captured. Don't auto-blueprint; let the user confirm
the requirements first.

## Quality bar

- **Intent, not implementation.** Requirements say *what must be true*; the
  blueprint decides *how*. Keep schema, stack, and slicing out of this document.
- **Every acceptance criterion is testable.** If you couldn't write a test for it,
  it's too vague — tighten it or make it an open question.
- **Synthesize from the source; don't interrogate.** Mine the notes/transcripts
  for everything they hold before asking the user — then ask only the few
  questions that genuinely block a coherent set.
- **Name the gaps loudly.** The open-questions list is the deliverable's sharp
  edge; a discovery that hides ambiguity behind confident prose just moves the
  surprise downstream. Flag assumptions inline for the user to veto.
- **Stable, referenceable IDs.** `REQ-<PREFIX>-NNN` / `AC-<PREFIX>-NNN.N` are
  permanent once issued — the blueprint and work orders trace to them. Extend the
  sequence; never renumber.
