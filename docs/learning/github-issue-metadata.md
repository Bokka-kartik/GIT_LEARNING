# GitHub issue metadata

## Why could a high-priority issue disappear from my filter?

I could write “High priority” in the description and still miss the issue when filtering by Priority. That shortcut assumes GitHub turns prose into a [field value](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/adding-and-managing-issue-fields). The workflow has to set the field itself.

I infer the issue type from the deliverable. The offline checks covered Bug, Feature, Task, Documentation and Experiment. A regression test for a fix still belongs with the Bug. I choose Experiment when the measurement itself is the goal. I check which native types and custom fields the repository actually offers.

A small fix can block a release even when users have a workaround. That gives me three separate questions. How urgent is it (**Priority**)? How much work is involved (**Effort**)? How badly does the bug affect users (**Severity**)? I leave **Target date** blank without a confirmed deadline.

## What can I change from a PR?

GitHub supports labels on a PR, but its issue fields live on issues. A label doesn’t create a link. I check for a real linked issue and separate permission before updating it. I won’t create an issue just to fill in fields. I keep existing values unless a correction is authorized, even if that leaves gaps.

[Personal Agent PR #1](https://github.com/Bokka-kartik/Personal_Agent/pull/1) merged. Its ten offline tests included a write that appeared to succeed but saved nothing. That’s why I [check the outcome](mcp-and-skills.md#what-did-the-tool-failure-tell-me) after a write. I haven’t verified live issue writes yet. Next I want to compare an authorized update with the fields GitHub actually saved.
