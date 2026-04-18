# Polyglot persistence

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Data](./README.md)

Using multiple database technologies within one system — each for the workload it's best at — rather than forcing one DB to serve all needs.

## What it is

A transactional service on Postgres, a full-text search on Elasticsearch, a cache on Redis, a social graph on Neo4j, analytics on BigQuery — all feeding off the same events.

## Why it matters

A single DB for everything compromises on every axis. Polyglot persistence is the pragmatic answer — with an operational cost.

## Key ideas

- Each DB is an extra runtime, backup plan, upgrade path
- Data synchronization between stores is a new problem
- Use it when the workload diversity justifies the cost — not by default

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _Cloud SQL + BigQuery + GCS._
- [ ] rf-board — _Firestore + Firebase Auth + FCM token store._
- [ ] Not yet implemented

## Related

- [Database types](./database-types.md)
- [CDC](./change-data-capture.md)

## References

- Sadalage & Fowler, *NoSQL Distilled* (2012)
