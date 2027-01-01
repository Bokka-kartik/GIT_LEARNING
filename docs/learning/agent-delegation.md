# Agent delegation

## Which part of this task is worth handing off?

In the [solo and paired review](personal-agent-learning-log-2026-12-07-to-2026-12-25.md#when-was-a-second-agent-worth-it), adding a reviewer cost time without finding another defect. Now I start alone. What could another worker check independently, and how would I verify the result?

For the [relay comparison](public-web-retrieval.md), one worker could study the public design while another traced the existing approval checks. I kept the decision with the lead. If one step needs the previous answer, handing it off adds coordination and another result to review.

## Does a different account give me isolation?

I assume a worker may inherit context from the lead. I first check what the account is allowed to see and which tools and files it can reach. Then I choose the lightest model likely to handle the context and pass a concrete check. A cheaper run can cost more if I have to repeat it.

Execution records for December 25–26, 2026 (IST) confirmed worker runs across three accounts with the same provider. Seeing another vendor in a menu told me nothing about which files its workers could access. [Separate worktrees](git-worktrees-and-backups.md) keep edits apart but share repository data.

I deferred cross-provider delegation. Before relying on isolation I want a disposable workspace with harmless files inside and outside the allowed directory, and evidence that out-of-scope reads and writes fail.

## What does a successful delegated run actually prove?

On December 31, 2026, I tried a local orchestration companion that dispatches work to an existing project and thread, checks its repository and revision, polls pending requests, and verifies the final receipt. Three independent local helper tasks could progress concurrently. The lead used the remaining five-hour session allowance to balance new work across accounts, rather than treating weekly quota as the immediate budget. Use the current quota display, avoid unnecessarily restarting active work, and preserve context when an exhausted account needs to be replaced.

Approval is not a routine "yes" to every prompt. A repository-specific read, test or intended file edit can be authorized, but broad operating-system access and unrelated commands do not become allowed merely because the worker asks. The live probe confirmed two authorized scoped operations and refusal of an unrelated proposal. Eleven offline tests and thirteen receipt checks passed, but an actual unauthorized command was never attempted, so the probe did not prove sandbox enforcement. Git worktrees are still not security sandboxes.

The useful outcome is reusable process, not more agents: an explicit target, bounded instructions, a separate review or validation role where justified, continuous monitoring, and a verified terminal result. Stop the loop on completion, exhausted quota, a real owner decision, or an unsafe request. Do not submit the same work twice on an uncertain result. See the [review fixture](github-review-workflow.md) for a concrete example of checking a write receipt.

## Is agent orchestration the same problem as PR review?

No. Dispatching tasks across accounts, monitoring work and managing scoped permissions is a different responsibility from independently reviewing and publishing PR findings. Reuse a worker only when the target and action are explicit, and allocate work against the current session allowance rather than an unrelated weekly counter. Keep active work on its existing account when possible. The orchestration helper remains local and is deferred; a future task must prove that automated dispatch and live monitoring work without granting broad access or creating needless worktrees. See [post-draft review](github-review-workflow.md#what-should-happen-after-a-draft-pr-is-opened) for the separate review design.
