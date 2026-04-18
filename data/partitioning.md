# Partitioning

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Data](./README.md)

Divide a logical dataset into pieces along a key — for manageability, query performance, or lifecycle management — without necessarily distributing across machines.

## What it is

Partitioning is sometimes used interchangeably with sharding; strictly, **partitioning** is the logical split (by key, range, hash), **sharding** is the physical distribution across nodes.

## Why it matters

Time-partitioned tables age out old data with a simple `DROP PARTITION`. Query-partitioned tables skip irrelevant partitions entirely (partition pruning).

## Key ideas

- Time-based partitioning for append-heavy data (logs, events, metrics)
- Hot partitions are the common trap — uneven key distribution
- BigQuery / Snowflake / Postgres declarative partitioning

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _BigQuery date-partitioned + clustered tables._
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Sharding](./sharding.md)
- [OLAP vs OLTP](./olap-vs-oltp.md)

## References

- PostgreSQL / BigQuery partitioning docs
