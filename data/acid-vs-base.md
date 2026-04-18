# ACID vs BASE

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Data](./README.md)

Two opposing transactional philosophies. ACID is the relational-database promise. BASE is the compromise many distributed stores make.

## What it is

- **ACID** — **A**tomicity, **C**onsistency, **I**solation, **D**urability
- **BASE** — **B**asically **A**vailable, **S**oft state, **E**ventual consistency

## Why it matters

ACID is the easier programming model. BASE is often the only feasible one at scale. Most real systems are a mix — ACID within a shard, BASE across shards.

## Key ideas

- ACID at single-node; extending across nodes = distributed transactions (expensive)
- BASE shifts complexity from the DB to the application (reconciliation, conflict resolution)
- The practical question: which invariants *must* be ACID? Narrow the set.

## Implementation in my projects

- [ ] Accel ERP — _ACID within Postgres; what sits outside?_
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firestore offers ACID within a transaction scope._
- [ ] Not yet implemented

## Related

- [Isolation levels](./isolation-levels.md)
- [Eventual consistency](../distributed-systems/eventual-consistency.md)
- [Distributed transactions](../distributed-systems/distributed-transactions.md)

## References

- Eric Brewer, "Towards robust distributed systems" (2000) — origin of BASE
