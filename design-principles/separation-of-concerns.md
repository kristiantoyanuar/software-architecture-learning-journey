# Separation of concerns

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Design Principles](./README.md)

Each module should address a single concern — a specific aspect of the system — and be kept separate from modules addressing other concerns.

## What it is

Coined by Dijkstra. The umbrella principle under which SRP, layered architecture, MVC, clean architecture, and most modular styles sit.

## Why it matters

Mixed concerns produce code where every change touches every test, every deploy, and every team. Separation gives you slices you can reason about and change independently.

## Key ideas

- "Concern" is a fuzzy term — a useful operational definition is "a reason the code would change"
- Horizontal separation (layers) vs vertical (bounded contexts, features)
- You can over-separate — separation has coordination cost

## Trade-offs

| Upside | Downside |
| --- | --- |
| Independent change | Cross-cutting features become painful if you split wrong |

## Implementation in my projects

- [ ] **Accel ERP** — _How are concerns separated? Modules? Packages?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [SOLID → SRP](./solid.md)
- [Cohesion & coupling](./cohesion-coupling.md)
- [Layered architecture](../architectural-styles/layered-architecture.md)
- [Bounded Context](../domain-driven-design/bounded-context.md)

## References

- Dijkstra, "On the role of scientific thought" (1974)
