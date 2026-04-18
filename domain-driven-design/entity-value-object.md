# Entity & Value Object

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Domain-Driven Design](./README.md)

Two fundamental modeling choices: does this thing have an identity that persists across changes (entity), or is it defined solely by its attributes (value object)?

## What it is

- **Entity** — has an identity (ID). Two customers named "Alice Smith" are different entities. Mutability expected.
- **Value Object** — defined by its attributes. Two `Money(100, USD)` instances are interchangeable. Immutable.

## Why it matters

Defaulting everything to a mutable entity is a common anti-pattern. Value objects cover huge swaths of a domain (addresses, money, date ranges, coordinates) and carry invariants far better.

## Key ideas

- Value objects are immutable; replace, don't mutate
- Equality by value, not by reference
- Primitive obsession → the case for value objects

## Implementation in my projects

- [ ] Accel ERP — _Money, date ranges, addresses as value objects?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Aggregate](./aggregate.md)
- [DDD overview](./ddd-overview.md)

## References

- Evans, *Domain-Driven Design* (2003), ch. 5
