# Hexagonal architecture (ports & adapters)

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Architectural Styles](./README.md)

Put the domain in the center. Everything external (UI, DB, message bus, third-party APIs) interacts through **ports** (interfaces owned by the domain) and **adapters** (concrete implementations outside).

## What it is

Alistair Cockburn, ~2005. The domain has no outgoing dependencies on infrastructure; the infrastructure depends inward on domain-owned interfaces.

## Why it matters

Makes the domain testable without any framework or I/O. Makes swapping infrastructure (e.g. SQL → NoSQL, REST → gRPC) a peripheral change, not a rewrite.

## Key ideas

- Dependency direction: always inward
- Primary (driving) ports — how the world invokes the domain
- Secondary (driven) ports — how the domain calls out
- Sibling styles: Onion, Clean — same core idea, different framings

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Onion](./onion-architecture.md)
- [Clean](./clean-architecture.md)
- [SOLID → DIP](../design-principles/solid.md)
- [Dependency Injection](../patterns/dependency-injection.md)

## References

- Alistair Cockburn, "Hexagonal architecture" (2005)
