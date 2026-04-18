# Replication

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Data](./README.md)

Keep copies of the same data on multiple nodes — for fault tolerance, read scaling, geographic proximity, or all three.

## What it is

- **Single-leader** — one writer, many read replicas. Simplest, most common.
- **Multi-leader** — writes to any node; conflict resolution required.
- **Leaderless** — Dynamo-style; reads and writes go to any quorum.

Replication can be synchronous (strong consistency, higher latency) or asynchronous (better throughput, replica lag).

## Why it matters

Replication is how you buy availability, read throughput, and geographic locality. Pick wrong and you either lose writes under partition or serve stale reads forever.

## Key ideas

- Replication lag is a real, visible phenomenon — design UX around it
- Synchronous replication is only "strong" if you wait for all replicas
- Multi-leader conflicts are the hardest problem here

## Implementation in my projects

- [ ] Accel ERP — _Cloud SQL read replicas?_
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firestore multi-region replication is implicit._
- [ ] Not yet implemented

## Related

- [Sharding](./sharding.md)
- [Consistency models](../distributed-systems/consistency-models.md)

## References

- Kleppmann, *Designing Data-Intensive Applications*, ch. 5
