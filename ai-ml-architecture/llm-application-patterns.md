# LLM application patterns

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [AI / ML Architecture](./README.md)

The recurring shapes for building features on top of LLM APIs: prompt + response, retrieval-augmented, structured output, tool use, multi-agent.

## What it is

Common patterns:
- **Direct prompting** — user input → prompt → LLM → formatted output
- **RAG** — retrieve context from a knowledge base, inject into prompt
- **Tool use / function calling** — LLM decides when to call external APIs
- **Structured output** — JSON schemas, tool schemas, constrained decoding
- **Agentic loops** — LLM drives a multi-step workflow with tools and memory

## Why it matters

LLM features are less about prompts, more about the surrounding system: retrieval, validation, observability, cost, latency, fallback.

## Key ideas

- Prompt caching cuts cost 5–10× on long system prompts — use it
- Structured output is almost always worth it over free-text parsing
- Observability: log full prompts and responses (safely), measure token costs
- Evaluation sets are the testing discipline for LLM features

## Implementation in my projects

- [ ] Accel ERP — _Spring AI — where is it used? Which pattern?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [RAG](./rag.md)
- [Agentic patterns](./agentic-patterns.md)
- [Prompt engineering](./prompt-engineering.md)

## References

- Anthropic cookbook
- Spring AI documentation
