# Prompt engineering

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [AI / ML Architecture](./README.md)

The practice of designing the input to an LLM to reliably produce the output you want — via instructions, examples, structure, and constraints.

## What it is

Techniques:
- **Zero-shot** — instructions only
- **Few-shot** — examples in the prompt
- **Chain-of-thought** — "think step by step"
- **Structured output** — JSON schemas, constrained decoding
- **System prompt** — role, tone, constraints
- **Prompt caching** — cache long static prefixes

## Why it matters

Before you fine-tune, before you RAG, often the fix is a better prompt. Prompt quality correlates with production reliability more than model choice.

## Key ideas

- Prompt caching on providers that support it — 5–10× cost savings on reused prefixes
- Explicit schemas beat "respond in JSON" instructions
- Evaluation sets to compare prompt revisions objectively
- Version prompts; they're production assets

## Implementation in my projects

- [ ] Accel ERP — _Spring AI uses these patterns internally._
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [LLM application patterns](./llm-application-patterns.md)

## References

- Anthropic prompt engineering guide
- "Prompt Engineering Guide" — promptingguide.ai
