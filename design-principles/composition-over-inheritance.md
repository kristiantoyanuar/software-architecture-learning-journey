# Composition over inheritance

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Design Principles](./README.md)

Prefer assembling behavior by composing objects over extending a base class hierarchy.

## What it is

Inheritance is the tightest coupling in OO: subclasses depend on implementation details of their parents. Composition couples only to interfaces.

## Why it matters

Deep inheritance hierarchies are brittle under change. Most "is-a" relationships in real domains turn out to be "has-a" or "behaves-like-a" in disguise.

## Key ideas

- Strategy, Decorator, and Policy patterns all implement composition
- Mixins / traits are a partial middle ground
- Inheritance is fine for closed hierarchies (algebraic data types), shaky for open ones

## Trade-offs

| Upside | Downside |
| --- | --- |
| Flexible, testable | More wiring code; need to manage object graphs |

## Implementation in my projects

- [ ] **Accel ERP** — _Any inheritance hierarchies that should have been composition?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [SOLID](./solid.md)
- [Dependency Injection](../patterns/dependency-injection.md)
- [Strategy pattern → Behavioral patterns](../patterns/behavioral-patterns.md)

## References

- *Design Patterns* — Gamma et al. (GoF), preface
- *Effective Java* — Bloch, item 18
