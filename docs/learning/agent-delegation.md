# Agent delegation

## Which part of this task is worth handing off?

In the [solo and paired review](personal-agent-learning-log-2026-12-07-to-2026-12-25.md#when-was-a-second-agent-worth-it), adding a reviewer cost time without finding another defect. Now I start alone. What could another worker check independently, and how would I verify the result?

For the [relay comparison](public-web-retrieval.md), one worker could study the public design while another traced the existing approval checks. I kept the decision with the lead. If one step needs the previous answer, handing it off adds coordination and another result to review.

## Does a different account give me isolation?

I assume a worker may inherit context from the lead. I first check what the account is allowed to see and which tools and files it can reach. Then I choose the lightest model likely to handle the context and pass a concrete check. A cheaper run can cost more if I have to repeat it.

Execution records for December 25–26, 2026 (IST) confirmed worker runs across three accounts with the same provider. Seeing another vendor in a menu told me nothing about which files its workers could access. [Separate worktrees](git-worktrees-and-backups.md) keep edits apart but share repository data.

I deferred cross-provider delegation. Before relying on isolation I want a disposable workspace with harmless files inside and outside the allowed directory, and evidence that out-of-scope reads and writes fail.
