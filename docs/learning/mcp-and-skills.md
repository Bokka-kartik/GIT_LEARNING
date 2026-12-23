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
