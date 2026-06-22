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

Each skill is a directory containing a `SKILL.md` plus a `references/` folder. Claude Code discovers skills placed in your skills directory.

### Personal (available in every project)

```bash
git clone https://github.com/heyalexrmz/apex-skills.git
cp -R apex-skills/skills/* ~/.claude/skills/
```

### Project-scoped (checked in alongside a repo)

```bash
mkdir -p .claude/skills
cp -R /path/to/apex-skills/skills/* .claude/skills/
```

Restart Claude Code (or start a new session) and the skills will be available. Verify with `/help` or by triggering one — e.g. ask Claude to *"spec this out as a blueprint."*

> The `bundles/*.skill` files are the original zip-packaged versions, kept for tools that consume the packaged format. For a normal Claude Code install, use `skills/` as shown above.

## Updating

```bash
cd apex-skills && git pull
cp -R skills/* ~/.claude/skills/
```

## License

See [LICENSE](LICENSE).
