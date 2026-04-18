# Clocks and ordering

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Distributed Systems](./README.md)

In a distributed system, physical clocks disagree and events don't have a universal order. Logical clocks (Lamport, vector clocks) give you partial ordering you can actually rely on.

## What it is

- **Lamport timestamps** — monotonic counter per node, merge on send/receive. Gives a consistent total order respecting causality.
- **Vector clocks** — per-node counter array. Detects concurrency (two events unordered).
- **Hybrid logical clocks (HLC)** — physical + logical, used in Spanner, CockroachDB.

## Why it matters

"When did this happen?" is a surprisingly hard question across nodes. Any distributed system that needs ordering (replication, audit, causal consistency) uses some logical clock.

## Key ideas

- Physical clocks drift; NTP bounds it, doesn't eliminate it
- Happens-before is a partial order, not a total one
- Many real bugs trace back to assuming `timestamp1 < timestamp2` means A happened before B

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Consistency models](./consistency-models.md)
- [Consensus algorithms](./consensus-algorithms.md)

## References

- Leslie Lamport, "Time, Clocks, and the Ordering of Events" (1978)
