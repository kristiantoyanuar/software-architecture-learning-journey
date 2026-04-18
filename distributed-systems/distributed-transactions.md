# Distributed transactions

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Distributed Systems](./README.md)

Transactions spanning multiple services or databases. The classical solution is two-phase commit (2PC); the modern answer is usually "don't — use a saga instead."

## What it is

- **2PC** — a coordinator asks all participants to prepare, then tells them to commit or abort. Blocks participants during the window.
- **3PC** — adds a pre-commit phase to avoid the blocking problem under specific failures (rarely used in practice).
- **Sagas** — abandon atomicity; use compensating transactions instead.

## Why it matters

Distributed atomicity is expensive. Understanding *why* 2PC scales poorly is prerequisite to understanding *why* microservices favor sagas.

## Key ideas

- 2PC holds locks during the coordinator round-trip — it does not scale for online traffic
- Any participant failure during commit phase creates manual recovery scenarios
- Sagas trade ACID for availability and compensations

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Saga pattern](../patterns/saga-pattern.md)
- [Consensus algorithms](./consensus-algorithms.md)
- [Eventual consistency](./eventual-consistency.md)

## References

- Gray & Lamport, "Consensus on Transaction Commit" (2006)
- Kleppmann, *Designing Data-Intensive Applications*, ch. 9
