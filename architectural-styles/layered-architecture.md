# Layered (n-tier) architecture

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Architectural Styles](./README.md)

Organize code into horizontal layers (presentation, application, domain, persistence) with dependencies flowing strictly downward.

## What it is

The default server-side organization for decades. Common variants: 3-tier (UI / BL / Data), 4-tier (add application), N-tier for enterprise stacks.

## Why it matters

Simple, well-understood, easy to staff. Comfortable cliché — which is also its failure mode: everything becomes a CRUD-shaped layered app, whether or not that fits the domain.

## Key ideas

- Strict layering: each layer talks only to the one below
- Closed layers (skip-nothing) vs open (skip allowed)
- Anemic domain model is the common anti-pattern
- Leaky abstractions turn "layers" into "rooms with holes in the walls"

## Trade-offs

| Upside | Downside |
| --- | --- |
| Familiar, simple | Often produces anemic, transaction-script code |

## Implementation in my projects

- [ ] Accel ERP — _Are layers strict or leaky?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Hexagonal](./hexagonal-architecture.md)
- [Onion](./onion-architecture.md)
- [Clean](./clean-architecture.md)

## References

- *Fundamentals of Software Architecture* — ch. 10
