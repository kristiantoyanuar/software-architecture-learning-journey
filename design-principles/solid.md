# SOLID

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Design Principles](./README.md)

Five OO design principles popularized by Robert C. Martin — useful heuristics, routinely over-applied.

## What it is

- **S** — Single Responsibility Principle
- **O** — Open/Closed Principle
- **L** — Liskov Substitution Principle
- **I** — Interface Segregation Principle
- **D** — Dependency Inversion Principle

## Why it matters

Each principle targets a specific kind of coupling that makes code hard to change. Understood individually (with trade-offs), they're useful. Invoked as a checklist, they tend to produce over-abstracted code.

## Key ideas

- SRP: "a class should have one reason to change" — the reason is a stakeholder, not a function count
- OCP: extend via new code, don't edit existing; in practice, via composition and DI
- LSP: subtypes must honor supertype contracts (pre/post-conditions, invariants)
- ISP: many small client-specific interfaces beat one fat one
- DIP: depend on abstractions, not concretions — but only at stable seams

## Trade-offs

| Upside | Downside |
| --- | --- |
| Lower coupling where applied well | Over-abstraction, indirection fatigue |

## Implementation in my projects

- [ ] **Accel ERP** — _Where does DI pay off? Where would breaking SRP be cleaner?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [Dependency Injection](../patterns/dependency-injection.md)
- [Cohesion & coupling](./cohesion-coupling.md)
- [Composition over inheritance](./composition-over-inheritance.md)

## References

- Robert C. Martin, *Clean Architecture* (2017), part III
- *A Philosophy of Software Design* — Ousterhout, for the counterpoint
