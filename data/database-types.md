# Database types

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Data](./README.md)

The major data-store families, each optimized for different access patterns and consistency needs.

## What it is

- **Relational (RDBMS)** — Postgres, MySQL. Tables, joins, transactions.
- **Document** — MongoDB, Firestore. Hierarchical JSON-like.
- **Key-value** — Redis, DynamoDB. Fast single-key access.
- **Wide-column** — Cassandra, Bigtable. Sparse, partitioned tables.
- **Graph** — Neo4j, Neptune. Relationships as first-class citizens.
- **Time-series** — InfluxDB, Timescale. Ordered by time, heavy writes.
- **Search** — Elasticsearch, OpenSearch. Inverted indices, full-text.
- **OLAP / columnar** — BigQuery, Snowflake, ClickHouse. Analytic scans.

## Why it matters

"Just use Postgres" is a fine default. Knowing when *not* to is the skill.

## Key ideas

- Match data shape and query pattern to the DB model
- Consistency, scaling model, and operational cost vary wildly
- Polyglot persistence is a pattern, not a default

## Implementation in my projects

- [ ] Accel ERP — _PostgreSQL / Cloud SQL._
- [ ] Pertamina Dashboard — _BigQuery (analytic)._
- [ ] rf-board — _Firestore (document)._
- [ ] Not yet implemented

## Related

- [Polyglot persistence](./polyglot-persistence.md)
- [OLAP vs OLTP](./olap-vs-oltp.md)

## References

- Kleppmann, *Designing Data-Intensive Applications*, ch. 2–3
