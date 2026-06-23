# Requirements brief template — the Requirement tier

`requirements.md` is the structured front of an Orbit plan: the product context
plus the numbered requirements that orbit-blueprint designs a build from. It is
deliberately **what must be true**, not how to build it — no schema, stack, or
slicing here; those are the blueprint's job.

It lives at `.orbit/<plan-slug>/requirements.md`. The `<plan-slug>` is the same
folder name the blueprint will use (project name for a new product; feature name
for a feature in an existing codebase), so discovery and the blueprint share one
plan folder.

## Structure

```markdown
# <Project / feature name> — Requirements

Client: <client/company> · Prefix: <PREFIX> · drafted <date> · status: draft

## Product context
- **Product:** <one-line description of what it is>
- **Problem:** <the core problem and who feels it today>
- **Primary outcome (success):** <what changes for the client when this ships>
- **Success metrics:** <how we'll know — concrete where possible>
- **Constraints:** <deadlines, budget, compliance, integrations that are fixed>

## Users & roles
| Role        | Can do / see                                  | Cannot do / see              |
|-------------|-----------------------------------------------|------------------------------|
| Admin       | Manage services, view all cases               | —                            |
| Staff       | Open and advance cases                         | Manage billing               |
| End client  | View their own case status                     | See other clients' cases     |

## Requirements
### REQ-<PREFIX>-001 — <short capability name>
<One sentence: the capability the product must have, stated as intent.>
**Acceptance criteria**
- AC-<PREFIX>-001.1 — <observable, testable condition>
- AC-<PREFIX>-001.2 — <observable, testable condition>

### REQ-<PREFIX>-002 — <short capability name>
<…>
**Acceptance criteria**
- AC-<PREFIX>-002.1 — <…>

## Non-goals (explicitly out of V1)
- <thing the client named as out of scope, or a reasonable cut to confirm>

## Open questions & assumptions
- **[gap]** <a requirement area nobody specified — e.g. password reset flow>
- **[ambiguous]** REQ-<PREFIX>-003 could mean X or Y — **assuming X**; confirm.
- **[contradiction]** Notes say weekly digest; the call said daily — which?
- **[for the blueprint]** Expected scale / multi-tenancy — a how-question, defer.
```

## Worked example (an excerpt)

```markdown
### REQ-CASE-004 — Deactivate a service
An admin can retire a service so it can no longer be chosen for new cases,
without affecting cases already using it.
**Acceptance criteria**
- AC-CASE-004.1 — An admin can mark a service inactive from the services list.
- AC-CASE-004.2 — An inactive service no longer appears in the case-open service dropdown.
- AC-CASE-004.3 — Cases already using the service keep working and still show it.
- AC-CASE-004.4 — A non-admin cannot deactivate a service.
```

Note what makes these good: each criterion is something a tester could
demonstrate, the visibility/permission rule (`.4`) is explicit, and the
snapshot-vs-live behavior (`.3`) — the kind of thing that's silently assumed and
gotten wrong — is stated rather than left implicit. Those criteria become the
blueprint's slice acceptance and, later, the work order's tests.

## ID rules

- **`PREFIX`** is a short uppercase tag for the project or area (`CASE`, `BILL`,
  `AUTH`). One prefix per area; pick it once.
- **`REQ-<PREFIX>-NNN`** numbers the requirements, zero-padded, monotonic. Once
  issued, an ID is permanent — the blueprint and work orders reference it. When a
  later discovery round adds requirements, **continue the sequence; never
  renumber** existing ones.
- **`AC-<PREFIX>-NNN.N`** numbers the acceptance criteria within a requirement.
  These trace all the way down: a work order's *Validation & Definition of Done*
  can name the AC its test proves, so coverage is auditable end to end.

## What does *not* belong here

- Data model, database choice, framework, file paths — the blueprint's territory.
- Slicing or sequencing — the blueprint proposes slices from these requirements.
- Estimates or points — the blueprint estimates once it knows the build shape.

Keep this document about the client's intent. The cleaner that separation, the
less the blueprint has to untangle.
