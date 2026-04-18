# Modular monolith

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Architectural Styles](./README.md)

A single deployable application with strict, enforced internal module boundaries — the operational simplicity of a monolith with most of the logical decoupling of microservices.

## What it is

Modules communicate via explicit public APIs; implementation details stay private. Tooling (package visibility, ArchUnit, build-level enforcement) prevents backdoor coupling.

## Why it matters

Most teams that "need microservices" actually need modularity. Modular monoliths give 80% of the structural benefits without the distribution tax.

## Key ideas

- Module boundaries = bounded contexts
- Enforced at build time, not just conventionally
- Easy to later split into services if real pressure appears

## Implementation in my projects

- [ ] Accel ERP — _Is this the current style? What enforces boundaries?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Monolithic](./monolithic.md)
- [Microservices](./microservices.md)
- [Bounded Context](../domain-driven-design/bounded-context.md)
- [Hexagonal](./hexagonal-architecture.md)

## References

- Simon Brown, "Modular monoliths" talk (2015+)
- Kamil Grzybek, "Modular Monolith Primer"
