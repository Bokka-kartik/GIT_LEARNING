# MCP and agent skills

## What should I understand before trying MCP?

The Model Context Protocol is a standard way for an AI application to connect to tools and context providers. It does not provide the model. Review what an MCP server can read or change before connecting it.

The local folder `playwright-mcp-test` suggests browser automation was being explored, but its package manifest only confirms a Playwright test dependency. That is not proof of an MCP integration.

### Skills are a separate layer

A skill is reusable instructions for a task or working style—not a model or necessarily an executable. Shared skills come from the installed library; see the [skills guide](../skills/README.md).

**Ponytail** favors the smallest complete change. **Caveman** makes replies terse without dropping technical facts. They change how an agent approaches or explains work; they do not make a weak model stronger.

## What is the difference between MCP and an agent skill?

MCP is a connection and permission layer for tools or context. A skill is instruction for how an agent should approach a task. The two can be used together: MCP may expose an email or calendar action, while a skill defines when and how an agent should use it.

A local model can discuss external actions, but that does not prove it can perform them. Browser automation or a Playwright package also does not prove that MCP is configured. Require a real MCP server, one exposed tool, client connection, and confirmed permission behavior before describing the integration as complete.

An email-action question illustrates the distinction: MCP could provide the external tool boundary, but generating instructions for sending email is not the same as completing the MCP integration or performing the action.

### A small trial

Try one small task. Check an MCP server's permissions and data access; compare a skill's result with and without it. Keep secrets out of the experiment.

## How should an agent work with a signed-in website?

A connected computer, a controllable browser, a signed-in website, and a completed task are four different states. Verify each separately. A reachable laptop alone does not prove that the agent can open a tab, play audio, or inspect the requested page.

### Reusable workflow

1. **Resolve the request.** Identify the intended website, exact link or item, requested outcome (read, listen, navigate, or act), and whether a particular device or browser was named. Respect the active account and the user's scope.
2. **Choose the appropriate access route.** For a normal data lookup, a supported connector or official API may be sufficient. If the user asks for their existing browser session or a visual/audio interaction, inspect that connected computer and select the requested browser (for example, Microsoft Edge). Use the host's supported browser or desktop controls. Do not assume an authenticated browser is available merely because a device is online.
3. **Navigate and verify.** Open or reuse an appropriate tab, confirm the destination and the signed-in state where relevant, then perform only the requested interaction. For a video, play the exact item and inspect the relevant visual content and spoken audio or captions; stop at the end of the requested segment. For a GitHub issue or a Stack Overflow question, confirm the title and URL before reading or interacting. Do not change settings, use unrelated accounts, extract cookies or credentials, or circumvent access controls.
4. **Recover from a blocked route.** If the device is reachable but the browser or audio control fails, report the specific failed layer and try a documented recovery or another authorised access route. If a public transcript or official API can answer the underlying question, use it and identify the source; do not imply that browser playback worked. If the user explicitly requires that browser or the alternative lacks necessary evidence, report the limitation and the smallest next step. Never repeatedly retry or widen access to overcome denial.
5. **Return evidence rather than assumptions.** Distinguish direct observation, site metadata, automatic transcripts and inference. For speech, identify the video, duration, source and useful timestamps; a post description is not a transcript. For authenticated actions, verify the actual outcome (for example, the resulting issue or PR URL), not just that the page opened. Request any necessary approval before consequential writes.

### A useful request template

> On my connected computer, use my existing signed-in Microsoft Edge session to open the supplied website or item. Navigate to the relevant content and perform the specified read-only check. Return the observed result and its source. If browser control is unavailable, explain the exact failing layer, try an appropriate authorised alternative if it can answer the question, and state what remains unverified. Do not change settings, log in to another account, or publish anything without permission.

### Evidence receipt

| Field | Record |
| --- | --- |
| Target | Requested site/item and intended outcome |
| Access | Computer reachable; browser control available or blocked; session confirmed or unknown |
| Method | Actual browser observation, authorised API, transcript, or another source |
| Result | Observed facts and relevant timestamps or links |
| Limits | What was not observed, what failed, and the next useful check |

**Learning example (sanitised):** A remote computer was reachable, but the browser-control session could not initialise. Public page metadata was available, but it did not establish the full spoken content. A separate public speech-transcription capability returned the complete transcript with timestamps. The underlying content question could therefore be answered, while the browser-playback route remained unverified. The lesson is to distinguish access layers and recover with evidence, not to declare every route unavailable after one control failure.

Keep an audit note like this free of machine names, personal paths, account identifiers, cookies, private URLs, credentials, or unrelated browsing history. Documentation is a reusable reference, not a guarantee that every host exposes the same controls; check availability and authority each time.

## What did the tool failure tell me?

Before I call something missing, I need evidence that the tool reached the right service, had permission and completed the search. The [model timeout](ai-agents-and-model-access.md#why-did-the-tool-never-run) showed why I first ask which step ran.

| Result | What I check or do next |
| --- | --- |
| Not found | Confirm the identifier and search scope. A hidden item can also look missing. |
| Service unavailable | Retry a safe read within a fixed limit or use an authorized source that supplies the same evidence. |
| Permission denied | Stop. Never switch routes to bypass a denial. |
| Rate limited | Honor the requested wait. Stop if it exceeds the retry budget. |
| Timeout | Check whether the operation took effect before [repeating a write](telegram-notification-reliability.md#would-a-retry-help). |

I kept [Agent Introspection Debugging](https://github.com/Bokka-kartik/Personal_Agent/blob/main/.agents/skills/agent-introspection-debugging/SKILL.md) for diagnosis. A fallback might save time but lose evidence about how the request failed. A generic fallback extension is still an idea. Next I’d simulate each failure on one read and check that the agent distinguishes an incomplete search from a confirmed miss.

## When does a new skill earn its own name?

I ask which request would select it over an existing skill and what different result I’d get. I tested the assumption that word overlap would tell me. A dress-code example matched a code reviewer, while a paraphrased duplicate slipped past the screen.

I compare triggers, callers, methods and deliverables. I **retain** a distinct skill, **compose** complementary methods, **extend** the existing entry for the same job or **defer** a duplicate. Review Judge combines Ponytail’s behavior checks with Caveman’s concise findings. That saves me from choosing between competing reviewers, but I still have to check what each contributes. I keep the original files, licenses and provenance intact.

[Personal Agent PR #2](https://github.com/Bokka-kartik/Personal_Agent/pull/2) merged the Skill Overlap Auditor after three fixes. The screen now reports trigger conflicts before trimming the list, leaves the decision open and runs through both validator entry points. The library grew from 118 to 119 canonical skills. All 49 tests and [hosted candidate screening](https://github.com/Bokka-kartik/Personal_Agent/actions/runs/51980610007) passed. Lexical screening only suggests candidates. I still have to judge whether their purposes overlap.

A fresh session found the auditor by following repository instructions without being told its name. Next I want to check whether the host discovers it at startup without those instructions.
