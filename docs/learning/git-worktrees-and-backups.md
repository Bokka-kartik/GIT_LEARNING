# Git worktrees and backups

## If I have two folders, do I have two copies?

If I assume each folder is an independent backup, I can lose both copies together. I check `git worktree list` and the common Git directory. A [linked worktree](https://git-scm.com/docs/git-worktree) has its own checkout and index but shares objects and most refs with the other worktrees. A separate clone has its own repository. Neither automatically preserves my uncommitted edits elsewhere.

The [stale starting commit](personal-agent-learning-log-2026-12-07-to-2026-12-25.md#could-i-hand-off-a-review-without-naming-a-skill) taught me to check the base. Even a clean worktree can point to a unique commit. I only remove an unused, clean worktree after the work is merged or explicitly settled.

I check staged, unstaged, untracked and ignored files, then preserve any unsaved work, unique commits and refs. If anything is uncertain I leave the worktree alone. Otherwise I use `git worktree remove` without force. Branch deletion is a separate decision.

## What would convince me I could restore it?

Before removing a duplicate file I compare its relative path and SHA-256 with the retained copy. A matching name or file count is too weak. I keep any mismatch for inspection, even if that costs space.

The mirrors matched the remote refs and passed Git’s integrity checks. I also verified the checksums by rereading the files from the backup. I still haven’t demonstrated an independent historical restore. Next I want to restore one snapshot into an empty directory without the original repository and compare its refs and files with the saved inventory.

## How do I update local repositories without losing work?

First identify the actual remote default branch; it may be called main, master or dev. Fetch the remote ref without modifying the current checkout. For a clean checkout on the default branch, use a fast-forward-only pull. If the branch has diverged, or the checkout is dirty or on a feature branch, stop rather than forcing a reset, automatic stash or branch switch.

In the repository-sync trial, the remote default refs could be refreshed independently of the active working trees. Several local branches were behind, but their checkouts contained changes or were on other branches. A successful fetch did not mean those active files had been updated. Report fetched refs, unchanged dirty or feature checkouts and actual fast-forward results separately so the next update can preserve work. A clean, inactive default-branch ref can also be fast-forwarded without checking it out, after verifying no worktree uses it and the new commit is a descendant. In the trial, five inactive default refs were advanced this way, two active default branches were already current, and a dirty default checkout was left intact. An explicitly disposable branch can be cleaned up only after verifying the closed PR, its head, other PR references and local state.
