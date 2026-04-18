# Agentic patterns

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [AI / ML Architecture](./README.md)

Architectures where an LLM drives a multi-step workflow: deciding what to do next, calling tools, observing results, adjusting — until a goal is reached or a limit is hit.

## What it is

Core loop: observe → think → act → observe. Tools are functions with schemas the model understands. Memory holds prior steps. Termination is a hard problem.

Patterns:
- **Single agent with tools** — simplest; works for most use cases
- **Planner/executor** — a planner LLM writes a plan; an executor runs it
- **Multi-agent** — specialized agents delegate (often overkill)
- **Human-in-the-loop** — pause for review on sensitive actions

## Why it matters

Agentic workflows unlock tasks requiring multi-step reasoning, but also create entirely new failure modes (loops, hallucinated tool calls, runaway cost).

## Key ideas

- Start with the simplest agent; escalate only when it actually fails
- Tool schemas and validation matter more than agent cleverness
- Step budgets and cost caps are mandatory in production
- Observability of agent decisions — log everything, review offline

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [LLM application patterns](./llm-application-patterns.md)
- [Prompt engineering](./prompt-engineering.md)

## References

- Anthropic, "Building effective agents" (2024)
