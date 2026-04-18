# Materialized views

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Data](./README.md)

A precomputed query result stored as a table — refreshed on a schedule, on change, or continuously — to serve expensive queries in a fraction of the time.

## What it is

Available as a native feature in Postgres, Oracle, BigQuery, Snowflake, and many warehouses. Also the essence of CQRS read models: the "view" is a separately-maintained denormalization.

## Why it matters

The read workload that would cripple a normalized schema becomes a single-table scan. The trade is freshness vs. cost.

## Key ideas

- Refresh strategy: full, incremental, trigger-based, event-driven
- Staleness budget needs to be explicit
- Conceptually identical to a CQRS read-model projection

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Denormalized counters (ELO, stats) play the role._
- [ ] Not yet implemented

## Related

- [CQRS](../patterns/cqrs.md)
- [Caching strategies](./caching-strategies.md)
- [Normalization & denormalization](./normalization-denormalization.md)

## References

- PostgreSQL / BigQuery materialized view docs
