# Learning log for December 7–25, 2026

The [November 15–December 6 log](ai-and-git-learning-log-2026-11-15-to-2026-12-06.md) ended with the idea of using Git worktrees for parallel sessions. I wanted to ask Personal Agent once, in plain English, and have it find the right repository, choose the instructions it needed and show me how it checked the result.

## Could I hand off a review without naming a skill?

**December 10–12.** I brought community skills together and added a rule for routing code reviews. I could check which skill ran and whether its findings pointed to changed lines.

**By December 19**, I had learned to check the starting commit first. An early worktree started from a stale local branch. Fetching updated the remote-tracking branch but left the original checkout in place. Starting a new worktree at the intended remote-tracking commit fixed the handoff.

A plain-English request selected the review skill. When one agent edited a setup guide, another reviewed the same diff and spotted a symlink detail. A local model’s review was inconclusive. CI passed independently, so I learned to record skill selection, review findings and test results separately.

I still don’t know how reliably an agent can choose the right repository as well as the right skill. My next check is to repeat the handoff in a fresh session and verify the checkout, starting commit, selected skill, exact diff and cleanup.

## What did one click prove?

By December 19, I could use SSH over a private connection to resume a terminal session from a phone. The remote shell found a shortcut that failed when invoked. Running the executable directly worked. I learned to test commands in the shell that will run them. I still needed to test app sign-in over that same route with the app’s own connection service disabled.

With only the frontend port forwarded, the phone loaded four mock groceries through a proxy. That established a read path. Write restrictions were still untested. I could capture dummy logs, but I couldn’t yet match a click to a backend request.

**December 19.** In a browser test, the four items loaded, the page showed an error when the backend stopped, and the items returned after restart. That sequence showed recovery in one run, something a screenshot of the working page couldn’t establish. A second agent found no issues in the temporary port change. I didn’t independently confirm the reported cleanup.

## When was a second agent worth it?

**December 21–23.** I changed the delegation guidance. Before splitting a task, I now ask what another agent can check independently and whether it has the access it needs.

In one blind comparison, the solo agent found all three planted defects with no false positives. A lead working with one reviewer got the same result. The pair used about three times as much combined agent runtime as the solo agent. Token costs were unavailable. On a similar task I would start alone and add a reviewer for a specific uncertainty, such as the symlink behavior.

I also planned four file-access checks. The host lacked the per-worker controls needed for the experiment, so none ran. Separate worktrees kept edits apart. Whether a worker could read or write outside its assigned directory remained unproven.

## December 23 — A branch looked like a new commit

Creating a branch at an existing commit could make an old commit look like a new push. The [notification workflow](../../.github/workflows/telegram-notify.yml) now checks whether a branch was created and whether the push introduced distinct commits. It skips tags and deleted branches. I recorded 14 passing offline simulations. Live delivery still needed its own check.

## Follow-up notes through December 25

**Tracing a real click.** My later phone test notes show the same request ID at the frontend, in the backend log and in the response. Four items came back. That linked one click to one backend request. The timing covered only processing on the development machine. I recorded 23 passing offline tests separately. The run also reported that the temporary route and both servers had stopped.

**Checking a batch of guides.** A looping clip could repeat its opening before capture ended. I checked for one beginning and one ending. I kept 18 spoken and three visual transcripts separate from the guides and assigned each guide its own output file. An independent check confirmed 21 unique guide numbers and working links. Assessing the explanations still required reading them.

**Running a model locally.** The [earlier phone tests](ai-agents-and-model-access.md#what-did-local-inference-teach) focused on usability. A later test produced a response locally. I still had no measure of how well the model could code.

**Deciding what to share.** Removing a file from a branch leaves earlier copies in Git history. I kept the original notes private and recorded the transferable lessons here. Reused material still needs attribution.

## Still open

- **Agent behavior.** Use the [tool-calling exercise](ai-agents-and-model-access.md#what-should-come-next) to check success, invalid input, execution failure and stopping conditions.
- **Tool access and cost.** Verify one [MCP tool and its permissions](mcp-and-skills.md#what-is-the-difference-between-mcp-and-an-agent-skill). Run the same harmless task with different agents. Then vary only the instructions and compare correctness, failures, time and cost against a baseline.
- **Isolated experiments.** Try network boot in a disposable VM. Follow the [container and cloud emulator sequence](local-development-and-cloud-emulation.md) with mock data. A local pass leaves cloud behavior untested.
