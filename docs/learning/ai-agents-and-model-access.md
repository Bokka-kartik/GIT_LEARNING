# AI agents and model access

## Why start with OpenClaw—and is there a better option?

OpenClaw is worth exploring if an open-source, customizable approach is what you want; verify its current license and extension options. That does not make it the best choice for everyone: compare it with Hermes on setup effort, model choices, tool access, privacy, reliability, and cost. “Better” depends on which of those matters most to you.

OpenClaw and Hermes commands were present in the initial inventory, but that does not prove either is configured or running. A fair comparison uses the same harmless task in both.

## How the pieces fit together

A **model** generates responses; an **agent** coordinates a task and may call tools; a **gateway** gives clients a common interface to model providers; a **UI** is where the person interacts. One product can combine these roles. For example, a gateway may let the same client switch providers while the agent handles tool use.

## Free-tier trade-offs

Free models can be enough for experiments and tasks that fit a provider's free tier. They will not suit every task: quotas, quality, latency, privacy terms, and outages matter. A gateway does not make upstream providers unlimited or free.

The local FreeLLMAPI project describes an OpenAI-compatible API that routes among providers. Before relying on it, check current provider limits, data terms, and fallback behavior; these can change.

### A working Claude CLI route

Claude CLI in Termux Ubuntu can send requests through a local FreeLLM endpoint. An `ANTHROPIC_BASE_URL` value pointing to `localhost:3001`, together with input usage recorded by the FreeLLM dashboard, confirms that an Anthropic-compatible client can reach a different provider through an API-compatible gateway.

The routing check also demonstrates that a locally running server is not assumed until a listener and HTTP endpoint are verified. Useful checks include `ss -ltnp | grep 3001`, `echo "$ANTHROPIC_BASE_URL"`, and `curl http://localhost:3001/`.

## What did local inference teach?

A quantized 1.7B model using Q4_K_M worked as a local phone experiment. A 7B model loaded, but was difficult and slow to use. Successful loading is not the same as practical inference: RAM use, inference speed, thermal load, and comfort still matter.

### Why did the tool never run?

I expected a model that advertised tool support to return a usable call. The first local run stopped because Ollama couldn’t find the configured model, `llama3.2:1b`. With Qwen 3 4B (`qwen3:4b`) available, Ollama accepted the request but didn’t finish the native call within 60 seconds. The [relay](public-web-retrieval.md) never tried to fetch the page. I learned nothing about the site or the retrieval safeguards from that timeout.

I kept the diagnosis local and limited it to two probes. On CPU, a simple “OK” took about 22 seconds, including seven seconds to load the model and time spent thinking. I repeated the tool request with the model already loaded and `think: false`. It still timed out. Available memory ran low. Cold loading alone couldn’t explain the warm failure, and I couldn’t confirm that thinking stopped.

Extending the deadline could hide a slow response. I’d first repeat the same local call with more free memory, a generation limit and a simulated reader. I need a complete, valid call before I can say this model works for the task.

## What should come next?

Learn the agent loop before adopting more agent frameworks:

1. Trace `User -> Model -> Tool decision -> Execution -> Result -> Model`.
2. Build one small Node.js tool.
3. Handle tool calls and inspect the tool result.
4. Test invalid input and execution failures.
5. Add iteration limits and clear success or stopping conditions.

The goal is to understand tool execution and error handling before comparing complete frameworks such as OpenClaw or Hermes.

## Cost control with TokenEconomizer

The local project tries to reduce repeated agent-session waste in three ways:

**Micro-skills** retain repository facts, **tool pruning** avoids unused tools, and **loop intervention** nudges an agent after repeated failures.

It is a cost-control tool, not a model or gateway. Its value depends on whether it saves money without lowering task quality.

For a comparison, run the same non-sensitive task and compare result quality, time, cost, and failures—not just token count. Keep credentials and personal data out of notes and test prompts.
