# Scaling strategies

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Scalability & Performance](./README.md)

Three ways to grow capacity: **vertical** (bigger machine), **horizontal** (more machines), **diagonal** (vertical first, horizontal once limits hit).

## What it is

Vertical is cheap operationally, capped by hardware. Horizontal is unbounded in theory but requires statelessness, distribution, and coordination. Diagonal is the pragmatic middle: scale up while you can, out when you must.

## Why it matters

Many teams over-engineer for horizontal scaling before measuring whether a bigger box would have worked for years.

## Key ideas

- Vertical hits a wall; horizontal hits complexity
- Stateless services scale horizontally almost for free
- DB scaling is usually the real bottleneck

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Scalability (QA)](../quality-attributes/scalability.md)
- [Stateless vs stateful](./stateless-vs-stateful.md)
- [Sharding](../data/sharding.md)

## References

- Abbott & Fisher, *The Art of Scalability*
