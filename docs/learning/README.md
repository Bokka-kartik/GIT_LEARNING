# Learning tracker

I start with a question, record what changed my mind and decide what to try next. The earlier logs give the background.

Use the installed learning-notes skill if available. Otherwise start from a real question and record the evidence and next experiment.

## Topics

| Topic | What to revisit | Status |
| --- | --- | --- |
| [AI agents and model access](ai-agents-and-model-access.md) | Gateways, model choices and a local tool call that timed out | Tried |
| [Agent delegation](agent-delegation.md) | When another worker helps and what isolation would prove | In progress |
| [MCP and agent skills](mcp-and-skills.md) | Tool failures, browser access and when to reuse a skill | In progress |
| [Public web retrieval](public-web-retrieval.md) | Signed-out access, complete passages and accurate citations | In progress |
| [Remote access reliability](remote-access-reliability.md) | Missing heartbeats and limits on recovery | In progress |
| [Local development and cloud emulation](local-development-and-cloud-emulation.md) | Docker, WSL, VirtualBox, Kubernetes tooling, and Floci | To explore |
| [Git worktrees and backups](git-worktrees-and-backups.md) | Shared history, safe default-branch updates, unique work and restore checks | In progress |
| [GitHub issue metadata](github-issue-metadata.md) | What belongs on an issue and what a PR label can tell me | In progress |
| [Telegram notification reliability](telegram-notification-reliability.md) | Which events deserve an alert and when a retry is safe | In progress |
| [Local model files and inference](local-model-inference.md) | Direct model downloads, compatible runtimes, TinyASR and offline inference | In progress |
| [Evidence-based pull request reviews](github-review-workflow.md) | Post-draft review, exact approval, receipt reconciliation, verified fixes and privacy | In progress |
| Git and GitHub | Existing repository workflows, CI, and hooks | Documented |

## Earlier learning logs

- [Personal Agent learning log, December 7–25, 2026](personal-agent-learning-log-2026-12-07-to-2026-12-25.md) — what I learned from a stale worktree, a traced request and a second reviewer.
- [AI and Git learning log: November 15–December 6, 2026](ai-and-git-learning-log-2026-11-15-to-2026-12-06.md) — distinct local-AI, agent, and Git-worktree progress; overlapping or already documented material is not repeated.

## Status labels

- **To explore** — read about it and try a small, safe example.
- **In progress** — actively learning or building with it.
- **Tried** — completed a hands-on example; add a short takeaway to the note.
- **Revisit** — useful, but details or understanding need refreshing.
- **Documented** — covered by the existing repository documentation.

## Existing Git documentation

Git and GitHub basics are already covered in the repository's [GitHub setup](../.github/README.md), [Git hooks](../.husky/README.md), and [contributing guidance](../../README.md). Keep those task-specific guides as the source of truth; this tracker should only link to them, not duplicate them.

## Initial inventory

On 2026-11-18, OpenClaw, Hermes, and Claude commands were available; Docker, WSL, VirtualBox, and `kubectl` were also present. Local project folders included FreeLLMAPI, TokenEconomizer, and Floci.

That only confirms commands and folders existed—not that services were configured or running. Tool details and free quotas change; check current sources before relying on them. No credentials or private configuration are recorded here.
