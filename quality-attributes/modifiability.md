# Modifiability

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Quality Attributes](./README.md)

The cost of making a specific change — measured in effort, risk, and blast radius.

## What it is

Sibling of maintainability, but more specific: modifiability asks "how expensive is *this* change?" not "is the code clean?"

## Why it matters

Architecture is largely about shaping the cost curve for future changes. A system optimized for maintainability may still be hard to modify in ways its structure didn't anticipate.

## Key ideas

- Change scenarios as architectural drivers
- Anticipated vs. unanticipated change
- Appropriate coupling — only where the coupling is intentional

## Trade-offs

| Upside | Downside |
| --- | --- |
| Faster iteration | Abstractions accrue; YAGNI risk |

## Implementation in my projects

- [ ] **Accel ERP** — _A modification that was cheap, one that was expensive — why?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [Maintainability](./maintainability.md)
- [Evolutionary architecture](../fundamentals/evolutionary-architecture.md)
- [Cohesion & coupling](../design-principles/cohesion-coupling.md)

## References

- *Software Architecture in Practice* — Bass, Clements, Kazman
