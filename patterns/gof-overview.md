# GoF patterns — overview

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Patterns](./README.md)

The 23 patterns catalogued in *Design Patterns* (Gamma, Helm, Johnson, Vlissides, 1994), grouped into creational, structural, and behavioral.

## What it is

**Creational** (5) — Abstract Factory, Builder, Factory Method, Prototype, Singleton.
**Structural** (7) — Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy.
**Behavioral** (11) — Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor.

## Why it matters

Pattern literacy gives you names. Once a team can say "this is a Strategy" or "this is a Chain of Responsibility," design conversations move faster and go further.

## Key ideas

- Patterns are compression, not recipes
- Some patterns are artifacts of language weakness (Singleton in languages with modules, Iterator before generators)
- Overuse turns code into a pattern museum

## Implementation in my projects

- [ ] Accel ERP — _Which GoF patterns do we actually use? Spring does DI; Builder shows up on DTOs._
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Composition over inheritance](../design-principles/composition-over-inheritance.md)
- [Dependency Injection](./dependency-injection.md)

## References

- *Design Patterns* — Gamma, Helm, Johnson, Vlissides (1994)
- *Head First Design Patterns* — Freeman & Robson (accessible entry point)
