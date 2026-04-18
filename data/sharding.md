# Sharding

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Data](./README.md)

Split a dataset across multiple database instances by a partitioning key — so that each shard holds a slice and no one machine is the bottleneck.

## What it is

Sharding strategies:
- **Hash-based** — shard = hash(key) mod N. Even distribution, painful to rebalance.
- **Range-based** — shard by key ranges. Good for range scans; hot-spot risk.
- **Directory/lookup** — central map of key → shard. Flexible, adds a hop.

## Why it matters

Single-node capacity is bounded. Sharding is the only way to scale writes horizontally. It's also the hardest DB decision to reverse.

## Key ideas

- Pick the shard key to distribute load evenly *and* match common queries
- Cross-shard queries are expensive — avoid them in the hot path
- Consistent hashing for painless rebalancing (Dynamo, Cassandra)

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firestore shards transparently; no manual sharding._
- [ ] Not yet implemented

## Related

- [Partitioning](./partitioning.md)
- [Replication](./replication.md)
- [Consistent hashing → Distributed systems](../distributed-systems/README.md)

## References

- Kleppmann, *Designing Data-Intensive Applications*, ch. 6
