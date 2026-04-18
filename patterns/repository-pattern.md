# Repository pattern

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Patterns](./README.md)

An abstraction over data access that makes collections of domain objects feel like an in-memory collection — regardless of the underlying store.

## What it is

Fowler (PEAA, 2002). A mediator between the domain and data-mapping layers, isolating the domain model from persistence concerns.

## Why it matters

Domain code shouldn't know whether it's backed by Postgres, DynamoDB, or an HTTP service. Repository gives you the seam.

## Key ideas

- One repository per aggregate root (DDD-style)
- Query methods expressed in domain terms, not SQL
- Common anti-pattern: making the repository a thin DAO — gains nothing
- Pairs naturally with Unit of Work for transactional semantics

## Implementation in my projects

- [ ] Accel ERP — _Spring Data repositories; how much domain vocabulary leaks out?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Unit of Work](./unit-of-work.md)
- [Specification pattern](./specification-pattern.md)
- [Aggregate](../domain-driven-design/aggregate.md)

## References

- Fowler, *Patterns of Enterprise Application Architecture* (2002)
- Vernon, *Implementing Domain-Driven Design* (2013)
