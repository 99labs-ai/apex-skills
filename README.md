# Apex Skills

A collection of **Agent Skills** for the Orbit / Apex SDLC workflow — taking a product from raw client input, through planning and executable work, to shipped and verified code, with control-tower visibility over the whole thing.

Each skill follows the open `SKILL.md` format, so it works with any coding agent that supports skills — [Claude Code](https://claude.com/claude-code), Cursor, Codex, and others.

**Pipeline** — raw input → shipped code:

| Skill | What it does |
|-------|--------------|
| **orbit-discovery** | Turns raw client input — meeting transcripts, call notes, email threads, a rough pitch — into a structured *Requirements* brief (numbered requirements with testable acceptance criteria) plus a gap analysis, ready to feed a blueprint. |
| **orbit-blueprint** | Interviews you, then produces an *Orbit Blueprint* — a single markdown doc blending a product PRD with a technical build spec, broken into numbered vertical slices ready to hand to a builder. |
| **orbit-work-orders** | Turns a blueprint requirement or slice into highly specific, agent-agnostic work orders that a coding agent can execute end-to-end. |
| **orbit-execute** | Drives a coding agent through building one work order: grounds in the real code, plans it, builds it on its own branch, proves it with tests, runs multi-round review until it converges, and closes it out in the `.orbit/` plan — resumable from a durable execution record. |
| **orbit-review** | Reviews a diff, branch, or PR in disciplined rounds — Blocking vs. Advisory findings across correctness/tests, spec alignment, and conventions/safety — tracing findings to the work order's acceptance criteria and the blueprint's decisions. |
| **orbit-bug-analyzer** | Analyzes a bug report end-to-end — reproduces it, diagnoses ranked root causes with evidence from the real code, and proposes test cases and ranked fixes in a Bug Analysis doc. |

**Control tower** — visibility over a running plan:

| Skill | What it does |
|-------|--------------|
| **orbit-status** | Reports where a plan stands — progress, budget/point drift, blockers, and what's next — reconciling what the plan claims against what git shows. Renders internal (points, $, drift) or client-facing (milestones only). |
| **orbit-sync** | Syncs a local `.orbit/` plan to the Apex control tower over the Apex MCP server (project / requirements / blueprint / phases / work orders), idempotently via an ID-mapping ledger, surfacing conflicts instead of overwriting. |

The pipeline runs left to right: **discovery** (requirements) → **blueprint** (what to build) → **work-orders** (executable units) → **execute** (build & certify each unit) → **review** (gate the merge) — with **bug-analyzer** feeding fixes back in, and **status** / **sync** giving visibility throughout.

## Repository layout

```
skills/      Unpacked skills (SKILL.md + references/) — the install source
bundles/     The original packaged .skill bundles (zip archives)
```

## Installation

### Claude Code plugin (one-command install)

This repo is also a [Claude Code plugin](https://code.claude.com/docs/en/plugins). Inside Claude Code, add the marketplace and install — no clone, no copying:

```text
/plugin marketplace add 99labs-ai/apex-skills
/plugin install apex-skills@apex
```

That installs all four skills as a versioned, updatable plugin. Plugin skills are namespaced, so you invoke them as `/apex-skills:orbit-blueprint` (model-invoked triggering by description works the same as ever). Update later with `/plugin marketplace update`.

### Recommended (any agent): [skills.sh](https://skills.sh) CLI

The [`skills`](https://skills.sh) CLI installs straight from this repo — no cloning — and handles agent-specific placement for you, so it's the easiest path regardless of which agent you use.

```bash
# Interactive — pick which skills, which agents, and the install scope
npx skills add 99labs-ai/apex-skills
```

Other handy variants:

```bash
# See what's in the repo without installing
npx skills add 99labs-ai/apex-skills --list

# Install everything, for all detected agents, globally, no prompts
npx skills add 99labs-ai/apex-skills --global --all

# Install one skill into all detected agents
npx skills add 99labs-ai/apex-skills --agent '*' --skill orbit-blueprint

# Try a skill once without installing it
npx skills use 99labs-ai/apex-skills@orbit-blueprint
```

Manage installed skills with `npx skills list`, `npx skills update`, and `npx skills remove`. Run `npx skills add --help` for the full set of agents and flags.

### Manual install

Each skill is a directory containing a `SKILL.md` plus a `references/` folder. Copy the ones you want into your agent's skills directory:

```bash
git clone https://github.com/99labs-ai/apex-skills.git
```

Then place the skill folders where your agent looks for them. For example, Claude Code:

```bash
# Personal (available in every project)
cp -R apex-skills/skills/* ~/.claude/skills/

# Or project-scoped (checked in alongside a repo)
mkdir -p .claude/skills && cp -R apex-skills/skills/* .claude/skills/
```

Other agents use their own skills directory — consult your agent's docs, or just use the `skills.sh` CLI above, which places files correctly for each agent automatically.

Start a new session and trigger a skill to confirm it loaded — e.g. ask the agent to *"spec this out as a blueprint."*

> The `bundles/*.skill` files are the original zip-packaged versions, kept for tools that consume the packaged format. For installs, use the `skills.sh` CLI or the `skills/` directory above.

## Updating

```bash
# If installed via the CLI
npx skills update

# If installed manually
cd apex-skills && git pull && cp -R skills/* ~/.claude/skills/
```

## License

See [LICENSE](LICENSE).
