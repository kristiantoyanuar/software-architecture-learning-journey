# Space-based architecture

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Architectural Styles](./README.md)

Remove the database from the hot path. A shared in-memory data grid ("space") serves reads and writes; changes are asynchronously replicated to disk. Built for extreme throughput and bursty load.

## What it is

Named after the "tuple space" concept. Processing units hold local copies of data and the grid keeps them in sync. The DB is the system of record but not the system of interaction.

## Why it matters

When the database is the bottleneck and classic caching isn't enough — ticketing, online auctions, trading platforms during market hours.

## Key ideas

- In-memory grid (Hazelcast, GridGain, Gemfire)
- Eventual write-through to the DB
- Horizontal scale by partitioning across processing units
- Operational complexity is high

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Caching strategies](../data/caching-strategies.md)
- [Eventual consistency](../distributed-systems/eventual-consistency.md)

## References

- *Fundamentals of Software Architecture* — ch. 15
