# Public web retrieval

## What could I learn from Agent-Reach without adopting it?

I wanted to read one public Stack Overflow thread. [Agent-Reach](https://github.com/Panniantong/Agent-Reach) helped me separate what a tool advertises, what’s available locally and what a request actually proves. I kept the existing Local Tool Relay. Copying code or importing a multi-service runtime would add dependencies and access I didn’t need.

My assumption was that the thread could be read signed out. I chose explicit approval for one exact URL and one read. A familiar hostname alone isn’t enough. The relay checks that the connection uses a public IP address, rejects redirects and stops at an access wall. If a page needs a session, that’s a separate [signed-in workflow](mcp-and-skills.md#how-should-an-agent-work-with-a-signed-in-website).

## Could a correct quote still mislead me?

Clipping “do not retry” to “retry” keeps an exact match and reverses the advice. I want a complete passage within the size limit, the selected answer’s identity and the exact approved citation. I’d rather get a [structured error](mcp-and-skills.md#what-did-the-tool-failure-tell-me) that identifies the failed check than a misleading fragment. I keep retrieval time separate from the answer’s date. A missing date stays unknown.

All **152 offline tests** passed. The [local model timed out](ai-agents-and-model-access.md#why-did-the-tool-never-run) before retrieval. I still need a successful local tool call, then a separately approved live read to compare the passage, link and dates with the page. Even a perfect match leaves relevance and accuracy for me to judge.
