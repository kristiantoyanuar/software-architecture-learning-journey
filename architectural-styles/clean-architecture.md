# Clean architecture

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Architectural Styles](./README.md)

Robert C. Martin's synthesis of Hexagonal, Onion, and similar styles into a single rings-of-dependency diagram: Entities → Use Cases → Interface Adapters → Frameworks & Drivers.

## What it is

Four rings. Inward dependencies only. Use cases (application-specific business rules) sit between entities (enterprise-wide rules) and interface adapters (controllers, presenters, gateways).

## Why it matters

Same goals as hexagonal/onion: testable core, swappable edges. The Clean Architecture label is widespread enough that naming it is useful even if the idea predates the book.

## Key ideas

- Use cases as the primary organizational unit
- Frameworks are details; the app doesn't care it's running under Spring/Express/Rails
- Can over-abstract for small apps — pragmatism matters

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Hexagonal](./hexagonal-architecture.md)
- [Onion](./onion-architecture.md)
- [Domain-Driven Design](../domain-driven-design/)

## References

- Robert C. Martin, *Clean Architecture* (2017)
