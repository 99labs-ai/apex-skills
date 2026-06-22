# Apex Skills

A small collection of [Claude Code](https://claude.com/claude-code) **Agent Skills** for the Orbit / Apex SDLC workflow — planning products, decomposing them into executable work, and analyzing bugs.

| Skill | What it does |
|-------|--------------|
| **orbit-blueprint** | Interviews you, then produces an *Orbit Blueprint* — a single markdown doc blending a product PRD with a technical build spec, broken into numbered vertical slices ready to hand to a builder. |
| **orbit-work-orders** | Turns a blueprint requirement or slice into highly specific, agent-agnostic work orders that a coding agent (Claude Code, Cursor, etc.) can execute end-to-end. |
| **orbit-bug-analyzer** | Analyzes a bug report end-to-end — reproduces it, diagnoses ranked root causes with evidence from the real code, and proposes test cases and ranked fixes in a Bug Analysis doc. |

The three work as a pipeline: **blueprint** (what to build) → **work-orders** (executable units) → and **bug-analyzer** feeds fixes back into the same pipeline.

## Repository layout

```
skills/      Unpacked skills — copy these into your skills directory
bundles/     The original packaged .skill bundles (zip archives)
```

## Installation

### Recommended: [skills.sh](https://skills.sh) CLI

The [`skills`](https://skills.sh) CLI installs straight from this repo — no cloning, and it works across Claude Code, Cursor, and other supported agents.

```bash
# Interactive — pick which skills and the install scope
npx skills add heyalexrmz/apex-skills
```

Other handy variants:

```bash
# See what's in the repo without installing
npx skills add heyalexrmz/apex-skills --list

# Install everything, globally, for all agents, no prompts
npx skills add heyalexrmz/apex-skills --global --all

# Install just one skill
npx skills add heyalexrmz/apex-skills --skill orbit-blueprint

# Try a skill once without installing it
npx skills use heyalexrmz/apex-skills@orbit-blueprint
```

Manage installed skills with `npx skills list`, `npx skills update`, and `npx skills remove`.

### Manual install

Each skill is a directory containing a `SKILL.md` plus a `references/` folder. Copy them into your skills directory by hand:

```bash
# Personal (available in every project)
git clone https://github.com/heyalexrmz/apex-skills.git
cp -R apex-skills/skills/* ~/.claude/skills/

# Or project-scoped (checked in alongside a repo)
mkdir -p .claude/skills && cp -R apex-skills/skills/* .claude/skills/
```

Restart Claude Code (or start a new session) and the skills will be available. Verify with `/help` or by triggering one — e.g. ask Claude to *"spec this out as a blueprint."*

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
