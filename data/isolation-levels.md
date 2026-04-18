# Isolation levels

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Data](./README.md)

How concurrent transactions affect each other — and which anomalies each level permits. The "I" in ACID, and the one most people don't really understand.

## What it is

SQL-standard levels, weakest to strongest:
- **Read Uncommitted** — dirty reads possible
- **Read Committed** — no dirty reads; non-repeatable reads possible
- **Repeatable Read** — no non-repeatable reads; phantoms possible (depends on engine)
- **Serializable** — as if transactions ran one at a time

Plus **Snapshot Isolation** (PostgreSQL default is effectively this), **Serializable Snapshot Isolation** (SSI).

## Why it matters

Default isolation on most databases is Read Committed — which permits write skew. Subtle data-integrity bugs trace back to isolation assumptions nobody wrote down.

## Key ideas

- Know your DB's actual default and what it guarantees
- Serializable is expensive; use it on the transactions that need it
- Write skew is the most common "hidden" anomaly

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [ACID vs BASE](./acid-vs-base.md)
- [Unit of Work](../patterns/unit-of-work.md)

## References

- Kleppmann, *Designing Data-Intensive Applications*, ch. 7
- "A Critique of ANSI SQL Isolation Levels" — Berenson et al. (1995)
