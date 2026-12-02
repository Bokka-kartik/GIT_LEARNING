# Skills

Vendor-neutral, reusable task instructions live in `.agents/skills/<skill-name>/SKILL.md`. This is the single source of truth and is discovered by Codex and Gemini CLI.

Claude Code discovers skills through `.claude/skills/`, so each entry there contains its name, description, and a pointer to the canonical file. Keep full instructions only in `.agents/skills/`.

## SKILL.md format

```markdown
---
name: <skill-name>        # matches the folder name
description: <one line: what it does and when to use it>
---

Plain step-by-step instructions.
```

## Learning notes

When creating or revising notes in [docs/learning/](../learning/README.md), follow the [learning-notes skill](../../.agents/skills/learning-notes/SKILL.md). It uses a few real questions as anchors, with concise explanations grounded in evidence—not a question for every heading.

## Rules

- Keep canonical skill instructions vendor-neutral.
- Add each new skill under `.agents/skills/` and create a small Claude discovery entry in `.claude/skills/`.
- See `.agents/skills/new-skill/SKILL.md` for the creation steps.

## Ponytail skills

This repo includes the six Ponytail skills: `ponytail`, `ponytail-review`,
`ponytail-audit`, `ponytail-debt`, `ponytail-gain`, and `ponytail-help`.
Their canonical instructions live in `.agents/skills/`, with Claude discovery
entries in `.claude/skills/`. Source and license details are in
[PONYTAIL-LICENSE.md](PONYTAIL-LICENSE.md).

## Additional vendored skill packs

All canonical instructions live in `.agents/skills/<skill-name>/SKILL.md`, with
matching Claude discovery pointers in `.claude/skills/<skill-name>/SKILL.md`:

- **Andrej Karpathy Skills** (`multica-ai/andrej-karpathy-skills`, MIT): `karpathy-guidelines`.
- **Headroom** (`headroomlabs-ai/headroom`, license at [HEADROOM-LICENSE.txt](HEADROOM-LICENSE.txt)): `headroom`.
- **Archify** (`tt-a1i/archify`, Apache-2.0): `archify` only; its bundled `LICENSE`, `LICENSE-MIT`, `NOTICE`, and `THIRD_PARTY_NOTICES.md` are retained with the skill.
- **Impeccable** (`pbakaus/impeccable`, Apache-2.0; [license](IMPECCABLE-LICENSE.txt)): `impeccable`.
- **i-have-adhd** (`ayghri/i-have-adhd`, MIT; [license](I-HAVE-ADHD-LICENSE.txt)): `i-have-adhd`.
- **ECC** (`affaan-m/ECC`, license at [ECC-LICENSE.txt](ECC-LICENSE.txt)): 49 curated cross-agent skills from `.agents/skills/`.
- **gstack** (`garrytan/gstack`, license at [GSTACK-LICENSE.txt](GSTACK-LICENSE.txt)): Core-10 workflow skills (`office-hours`, `autoplan`, `plan-ceo-review`, `plan-eng-review`, `review`, `qa`, `ship`, `careful`, `freeze`, `unfreeze`).
- **BMAD-METHOD** (`bmad-code-org/BMAD-METHOD`, license at [BMAD-METHOD-LICENSE.txt](BMAD-METHOD-LICENSE.txt)): 31 skills from `skills/` (`core-tools`, `method`, `toolsmith`, `founder`, `creative`).
- **claude-mem** (`thedotmack/claude-mem`, license at [CLAUDE-MEM-LICENSE.txt](CLAUDE-MEM-LICENSE.txt)): 11 standalone workflow skills (`babysit`, `design-is`, `do`, `handoff`, `learn-codebase`, `make-plan`, `oh-my-issues`, `pathfinder`, `standup`, `what-the`, `wowerpoint`). MCP-only and maintainer-release skills were omitted.
