# Dependency Injection

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Patterns](./README.md)

Supply a component's collaborators from outside rather than letting it create them — typically via constructor parameters, setters, or a framework container.

## What it is

A concrete technique for implementing the Dependency Inversion Principle. "Don't call us, we'll call you" — the object graph is wired at the edges, not inside the objects.

## Why it matters

DI makes dependencies explicit (typed arguments, not hidden lookups), swappable for tests (inject a fake), and movable (same class, different runtime wiring).

## Key ideas

- Constructor injection is the default; setter injection for optional deps
- DI ≠ DI containers — you can inject by hand
- Avoid service locators; they hide the graph

## Implementation in my projects

- [ ] **Accel ERP** — _Spring-managed; most services are constructor-injected._
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [SOLID → DIP](../design-principles/solid.md)
- [Testability](../quality-attributes/testability.md)
- [Composition over inheritance](../design-principles/composition-over-inheritance.md)

## References

- Martin Fowler, "Inversion of Control Containers and the Dependency Injection pattern" (2004)
