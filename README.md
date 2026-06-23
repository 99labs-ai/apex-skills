# Apex Skills

A small collection of **Agent Skills** for the Orbit / Apex SDLC workflow — planning products, decomposing them into executable work, and analyzing bugs.

Each skill follows the open `SKILL.md` format, so it works with any coding agent that supports skills — [Claude Code](https://claude.com/claude-code), Cursor, Codex, and others.

| Skill | What it does |
|-------|--------------|
| **orbit-blueprint** | Interviews you, then produces an *Orbit Blueprint* — a single markdown doc blending a product PRD with a technical build spec, broken into numbered vertical slices ready to hand to a builder. |
| **orbit-work-orders** | Turns a blueprint requirement or slice into highly specific, agent-agnostic work orders that a coding agent can execute end-to-end. |
| **orbit-execute** | Drives a coding agent through building one work order: grounds in the real code, plans it, builds it on its own branch, proves it with tests, runs multi-round review until it converges, and closes it out in the `.orbit/` plan — resumable from a durable execution record. |
| **orbit-bug-analyzer** | Analyzes a bug report end-to-end — reproduces it, diagnoses ranked root causes with evidence from the real code, and proposes test cases and ranked fixes in a Bug Analysis doc. |

The skills work as a pipeline: **blueprint** (what to build) → **work-orders** (executable units) → **execute** (build & certify each unit) → and **bug-analyzer** feeds fixes back into the same pipeline.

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
