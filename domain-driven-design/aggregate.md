# Aggregate

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Domain-Driven Design](./README.md)

A cluster of domain objects treated as a single unit for consistency purposes, accessed only through its root. Transactions don't cross aggregate boundaries.

## What it is

One entity is designated the **aggregate root**; external code holds references only to it. Invariants within the aggregate are guaranteed; invariants *across* aggregates are eventually consistent.

## Why it matters

Aggregates are where you decide what must be immediately consistent. Get it right and you get clean locking semantics; get it wrong and you get lock contention or broken invariants.

## Key ideas

- Keep aggregates small — one aggregate per transaction
- External refs go to roots only, by ID
- Cross-aggregate consistency via domain events

## Implementation in my projects

- [ ] Accel ERP — _What are the aggregates? Are they small enough?_
- [ ] Pertamina Dashboard
- [ ] rf-board — _"Session" is aggregate-like._
- [ ] Not yet implemented

## Related

- [Entity & Value Object](./entity-value-object.md)
- [Repository pattern](../patterns/repository-pattern.md)
- [Domain events](./domain-events.md)

## References

- Vaughn Vernon, "Effective Aggregate Design" (3-part paper, 2011)
- Evans, *Domain-Driven Design* (2003)
