# Shared agent skills

Use an installed shared library for reusable skills and keep project-specific instructions in [AGENTS.md](../../AGENTS.md). Confirm the active client can discover the relevant skill before relying on it. Normal builds and tests do not require the library.

This cleanup removes only byte-identical skill folders and their pointer-only Claude entries. Different or missing skills remain until separately reviewed. Provider settings, CI workflows, and Git hooks remain unchanged.

For [learning notes](../learning/README.md), use the installed learning-notes skill when available. Otherwise start with a real question, cite the evidence, and distinguish what you tested from what still needs a trial.

## Historical license notices

These notices document previously vendored material.

- **Andrej Karpathy Skills** (`multica-ai/andrej-karpathy-skills`, MIT): `karpathy-guidelines`.
- **Headroom** (`headroomlabs-ai/headroom`, license at [HEADROOM-LICENSE.txt](HEADROOM-LICENSE.txt)): `headroom`.
- **Archify** (`tt-a1i/archify`, Apache-2.0): `archify` only; its bundled `LICENSE`, `LICENSE-MIT`, `NOTICE`, and `THIRD_PARTY_NOTICES.md` are retained with the skill.
- **Impeccable** (`pbakaus/impeccable`, Apache-2.0; [license](IMPECCABLE-LICENSE.txt)): `impeccable`.
- **i-have-adhd** (`ayghri/i-have-adhd`, MIT; [license](I-HAVE-ADHD-LICENSE.txt)): `i-have-adhd`.
- **ECC** (`affaan-m/ECC`, license at [ECC-LICENSE.txt](ECC-LICENSE.txt)): 49 curated cross-agent skills from `.agents/skills/`.
- **gstack** (`garrytan/gstack`, license at [GSTACK-LICENSE.txt](GSTACK-LICENSE.txt)): Core-10 workflow skills (`office-hours`, `autoplan`, `plan-ceo-review`, `plan-eng-review`, `review`, `qa`, `ship`, `careful`, `freeze`, `unfreeze`).
- **BMAD-METHOD** (`bmad-code-org/BMAD-METHOD`, license at [BMAD-METHOD-LICENSE.txt](BMAD-METHOD-LICENSE.txt)): 31 skills from `skills/` (`core-tools`, `method`, `toolsmith`, `founder`, `creative`).
- **claude-mem** (`thedotmack/claude-mem`, license at [CLAUDE-MEM-LICENSE.txt](CLAUDE-MEM-LICENSE.txt)): 11 standalone workflow skills (`babysit`, `design-is`, `do`, `handoff`, `learn-codebase`, `make-plan`, `oh-my-issues`, `pathfinder`, `standup`, `what-the`, `wowerpoint`). MCP-only and maintainer-release skills were omitted.
