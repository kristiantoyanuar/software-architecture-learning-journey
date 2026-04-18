# Onion architecture

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Architectural Styles](./README.md)

Concentric rings: domain model at the core, domain services, application services, infrastructure on the outside. Dependencies point inward.

## What it is

Jeffrey Palermo, 2008. A sibling of hexagonal — different framing, same principle: domain depends on nothing; infrastructure depends on domain.

## Why it matters

Enforces a testable, swappable infrastructure boundary. Especially popular in the .NET world.

## Key ideas

- Four rings: domain model / domain services / application services / infrastructure
- Tests can target the inner rings with no framework
- Often conflated with Clean; differences are mostly cosmetic

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Hexagonal](./hexagonal-architecture.md)
- [Clean](./clean-architecture.md)

## References

- Jeffrey Palermo, "The Onion Architecture" (2008)
