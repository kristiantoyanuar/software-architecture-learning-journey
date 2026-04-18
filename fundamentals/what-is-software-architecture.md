# What is software architecture?

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Fundamentals](./README.md)

The set of significant design decisions about a software system — the structure, the key components, their relationships, and the constraints that guide them.

## What it is

Competing definitions (Fowler, Bass/Clements/Kazman, Booch, Martin). Common thread: *decisions that are hard to change later*.

## Why it matters

Architecture sets the ceiling on quality attributes — you can't performance-tune your way out of a fundamentally wrong structural choice.

## Key ideas

- Structural decisions vs. implementation details
- The "what's hard to change" test
- Architecture as a shared understanding, not a document

## Trade-offs

| Upside | Downside |
| --- | --- |
| Intentional shape of the system | Over-architecting wastes time |
| Shared vocabulary | Decisions ossify if not revisited |

## Implementation in my projects

- [ ] **Accel ERP** — _Describe the macro shape: modular monolith? Layered? Where are the seams?_
- [ ] **Pertamina Dashboard** — _Describe the pipeline-centric architecture._
- [ ] **rf-board** — _Firebase-centric, event-driven via Eventarc — what were the defining decisions?_
- [ ] Not yet implemented

## Related

- [Architecture vs. design](./architecture-vs-design.md)
- [Architectural thinking](./architectural-thinking.md)
- [Architectural Decision Records](./architectural-decision-records.md)

## References

- *Fundamentals of Software Architecture* — Richards & Ford (2020), ch. 1
- Martin Fowler, "Who Needs an Architect?" — IEEE Software (2003)
