# Unit of Work

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Patterns](./README.md)

An object that tracks changes to domain objects within a business transaction and coordinates writing them out as a single atomic unit.

## What it is

Fowler (PEAA). The counterpart to Repository — repositories read and track; Unit of Work commits. In many frameworks (JPA's `EntityManager`, EF's `DbContext`) it's implicit.

## Why it matters

Naive approaches update the DB on every domain-layer mutation, producing N trips and inconsistent states on failure. Unit of Work gives you one commit boundary per business operation.

## Key ideas

- Track new, dirty, and removed entities
- Commit is atomic; rollback discards all tracked changes
- Scope: typically one-per-request or one-per-business-operation

## Implementation in my projects

- [ ] Accel ERP — _JPA `EntityManager` as UoW; transaction boundaries._
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Repository pattern](./repository-pattern.md)
- [Transactions → Isolation levels](../data/isolation-levels.md)

## References

- Fowler, *Patterns of Enterprise Application Architecture* (2002)
