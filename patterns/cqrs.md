# CQRS — Command Query Responsibility Segregation

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Patterns](./README.md)

Split the write model (commands) from the read model (queries) — possibly into separate code paths, data stores, and services.

## What it is

Greg Young, circa 2010. Writes optimize for consistency and invariants; reads optimize for shape and speed. The two sides don't have to share a data model.

## Why it matters

Reads and writes have radically different requirements at scale. CQRS gives you the freedom to optimize each without the other's constraints. Often paired with event sourcing.

## Key ideas

- Commands mutate, return no domain data
- Queries read, never mutate
- Eventually-consistent read models are the common case
- Start with logical CQRS (same DB, separate models) before physical CQRS (separate DBs)

## Trade-offs

| Upside | Downside |
| --- | --- |
| Independent scaling, tailored read models | Consistency lag, operational complexity |

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _Read-optimized analytics is a kind of CQRS._
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Event Sourcing](./event-sourcing.md)
- [Materialized views](../data/materialized-views.md)
- [Event-driven architecture](../architectural-styles/event-driven-architecture.md)

## References

- Greg Young, "CQRS Documents" (2010)
- Martin Fowler on CQRS — martinfowler.com/bliki/CQRS.html
