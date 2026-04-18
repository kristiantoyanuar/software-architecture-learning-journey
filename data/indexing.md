# Indexing

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Data](./README.md)

A secondary data structure (B-tree, LSM, hash, inverted, …) that speeds up specific queries at the cost of write overhead and storage.

## What it is

- **B-tree** — the RDBMS default; great for range queries
- **LSM-tree** — write-optimized (Cassandra, RocksDB, LevelDB)
- **Hash** — exact match only; no ranges
- **Inverted** — full-text, tag lookup (Elasticsearch)
- **Partial / filtered / covering** — indexes with specific shapes

## Why it matters

Queries live or die by indexing. Missing an index turns an O(log n) lookup into a full-table scan; redundant indexes slow every write.

## Key ideas

- Explain-plan is your first tool, not your last
- Index the columns queries filter/sort on, not every column
- Composite index order matters (leftmost prefix rule)

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _BigQuery has no indexes in the classic sense; partitioning and clustering play the role._
- [ ] rf-board — _Firestore composite indexes per query._
- [ ] Not yet implemented

## Related

- [Normalization & denormalization](./normalization-denormalization.md)

## References

- Kleppmann, *Designing Data-Intensive Applications*, ch. 3
