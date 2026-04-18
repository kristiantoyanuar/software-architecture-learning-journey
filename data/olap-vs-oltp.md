# OLAP vs OLTP

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Data](./README.md)

Two fundamentally different workload shapes. Mixing them in one store is a common architectural mistake.

## What it is

- **OLTP** (Online Transaction Processing) — many small, latency-sensitive reads and writes, row-oriented. Postgres, MySQL.
- **OLAP** (Online Analytical Processing) — few large, throughput-oriented scans, column-oriented. BigQuery, Snowflake, ClickHouse.

## Why it matters

Running big analytical queries on your OLTP DB pegs the box and slows every user request. Separate stores — with an ETL/CDC pipeline between them — is the standard solution.

## Key ideas

- Columnar stores compress and scan fast; row stores read/write records fast
- Data warehouse = the OLAP target
- Modern "HTAP" systems try to do both; mostly they still separate internally

## Implementation in my projects

- [ ] Accel ERP — _Where does the boundary sit?_
- [ ] Pertamina Dashboard — _BigQuery as the OLAP; source is SAP (OLTP)._
- [ ] rf-board — _No OLAP layer; dashboards use on-demand Firestore reads._
- [ ] Not yet implemented

## Related

- [Database types](./database-types.md)
- [Change Data Capture](./change-data-capture.md)

## References

- Kleppmann, *Designing Data-Intensive Applications*, ch. 3
