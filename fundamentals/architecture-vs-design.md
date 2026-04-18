# Architecture vs. design

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Fundamentals](./README.md)

A fuzzy line: architecture is the set of decisions that are hard to reverse; design is everything else.

## What it is

"Architecture is about the important stuff. Whatever that is." — Ralph Johnson. The practical heuristic: if getting it wrong means a rewrite, it's architecture.

## Why it matters

Treating every design decision as architectural is paralyzing. Treating none as architectural is how you get a big ball of mud.

## Key ideas

- Reversibility as the dividing line
- Architecture decisions constrain design decisions
- Both involve trade-offs; architecture's are costlier to revisit

## Trade-offs

| Upside | Downside |
| --- | --- |
| Right attention to costly decisions | The boundary is never crisp |

## Implementation in my projects

- [ ] **Accel ERP** — _Which decisions would cost weeks to reverse?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [What is software architecture?](./what-is-software-architecture.md)
- [Trade-off analysis](./trade-off-analysis.md)

## References

- Martin Fowler, "Who Needs an Architect?" (2003)
