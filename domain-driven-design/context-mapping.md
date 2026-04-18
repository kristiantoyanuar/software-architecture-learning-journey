# Context mapping

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Domain-Driven Design](./README.md)

How bounded contexts relate to each other — technically *and* politically. A small catalog of integration patterns.

## What it is

Classic DDD patterns: **Partnership**, **Shared Kernel**, **Customer-Supplier**, **Conformist**, **Anti-Corruption Layer**, **Open Host Service** (+ **Published Language**), **Separate Ways**, **Big Ball of Mud**. Each implies a different coupling and coordination cost.

## Why it matters

Integration decisions between contexts are often more consequential than decisions within any one context. Context mapping makes the trade-offs explicit.

## Key ideas

- The map is also an org-political document
- "Conformist" and "Separate Ways" are valid choices, not failures
- Anti-corruption layer is the default when you don't control the other side

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _SAP integration — Conformist or ACL?_
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Bounded Context](./bounded-context.md)
- [Anti-corruption layer](../patterns/anti-corruption-layer.md)

## References

- Eric Evans, *Domain-Driven Design* (2003), ch. 14
- Vaughn Vernon, *Implementing DDD* (2013)
