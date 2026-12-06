# Learning log: November 15–December 6, 2026

This log keeps distinct progress from two retrospective summaries of past chats. They are not full transcripts, so dates and details are included only where those summaries support them. Discussions and plans are not treated as completed implementations. Existing topic notes remain the place for explanations already covered.

## What did I test or compare with local AI?

One summary says a local model was run through LM Playground on November 19. Another records an Ollama experiment on November 21: running `llama3.2:1b`, checking loaded models and processes, observing CPU and memory use, then stopping the model. The summaries do not establish whether these were separate experiments, so the exact runtime history remains unclear.

The November 21 summary also records evaluating OmniRoute on an 8 GB laptop. Local use made the machine sluggish, so the decision was to postpone it rather than use its paid cloud option. This was a resource-fit decision, not a completed deployment.

On November 22, Hugging Face, llama.cpp, and Ollama were compared by role: model ecosystem and discovery, local inference, and local model management. This was conceptual exploration; no Hugging Face-to-Ollama workflow was confirmed.

## What did I explore about agents and external tools?

On November 21, MCP was considered for connecting a local AI setup to external applications, including email and offline Word or Excel workflows. This remained exploration: no completed MCP server or application integration is evidenced. See [MCP and agent skills](mcp-and-skills.md) for the tool-access distinction.

On November 24, an engineering-first, progressive AI learning path using Node.js was selected, with one track at a time. The existing [AI agents and model access](ai-agents-and-model-access.md) note already captures the proposed agent-loop and tool-calling exercises, so they are not repeated here; the summaries do not confirm those exercises were implemented.

A November 22 discussion also selected a cross-tool coding direction called “Architecture C.” The available summary does not preserve its design details, so this log cannot explain its components or claim it was built.

## How did parallel sessions connect to Git?

On November 30, concurrent AI coding sessions and cmux were explored, including how terminal-managed sessions compare with sessions in desktop apps. This was conceptual; no cmux installation or multi-agent setup is confirmed.

On December 1, Git worktrees were understood as separate working directories and branches that share repository data. This could support parallel work without creating separate clones, but the available summary does not confirm that a worktree was actually created or used.

## What is still unknown?

These notes reconstruct only the evidence in the two summaries. They do not establish what happened in every chat, whether the LM Playground and Ollama references describe separate runs, or whether the discussed agent and MCP ideas were later implemented.
