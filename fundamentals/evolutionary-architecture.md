# Evolutionary architecture

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Fundamentals](./README.md)

An architecture designed to support guided, incremental change across multiple dimensions — protected by automated **fitness functions** that fail the build when a quality attribute regresses.

## What it is

Neal Ford, Rebecca Parsons, Patrick Kua (2017). The architecture isn't a static drawing; it's a set of constraints you enforce continuously, just like tests enforce behaviour.

## Why it matters

All long-lived systems change. Either change is planned for — or it's a liability that accumulates until a rewrite. Fitness functions let you evolve *and* sleep at night.

## Key ideas

- Fitness functions: automated, objective checks on quality attributes (latency budgets, cyclomatic complexity, coupling metrics, security scans)
- Incremental change as a first-class goal
- Appropriate coupling — deliberate, not accidental

## Trade-offs

| Upside | Downside |
| --- | --- |
| Architecture stays relevant | Fitness functions take effort to write and tune |
| Regressions caught in CI | Can feel like over-engineering early on |

## Implementation in my projects

- [ ] **Accel ERP** — _Any CI checks that qualify as fitness functions? (Coverage thresholds? Latency tests?)_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [Architectural thinking](./architectural-thinking.md)
- [Testing](../testing/)
- [Observability](../observability/)

## References

- Ford, Parsons, Kua — *Building Evolutionary Architectures* (2nd ed., 2023)
