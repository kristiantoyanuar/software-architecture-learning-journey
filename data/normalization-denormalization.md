# Normalization & denormalization

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Data](./README.md)

Normalize: eliminate redundancy by splitting data across tables. Denormalize: trade storage and update complexity for read performance.

## What it is

Codd's normal forms (1NF–BCNF) guide relational modeling. Denormalization is the deliberate backward step for performance or model fit. Document stores push you toward denormalization by default.

## Why it matters

Over-normalized schemas generate expensive joins. Over-denormalized schemas generate update anomalies and stale data. The trade-off is per-access-pattern.

## Key ideas

- Normalize for writes, denormalize for reads
- CQRS formalizes the "both" solution
- Document-DB embedding ≈ denormalization; decide per aggregate

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Denormalized fields (ELO, stats) for read-heavy dashboards._
- [ ] Not yet implemented

## Related

- [Database types](./database-types.md)
- [Materialized views](./materialized-views.md)
- [CQRS](../patterns/cqrs.md)

## References

- Kleppmann, *Designing Data-Intensive Applications*, ch. 2
