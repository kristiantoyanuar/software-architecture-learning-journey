# Saga pattern

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Patterns](./README.md)

A sequence of local transactions across multiple services, with compensating actions to undo partial progress if any step fails. The alternative to distributed 2PC.

## What it is

Two flavors:
- **Choreography** — each service listens to events and decides its next action
- **Orchestration** — a central saga coordinator tells each service what to do

## Why it matters

Distributed transactions (2PC) don't scale and couple services at the database layer. Sagas trade strong consistency for availability and autonomy.

## Key ideas

- Compensations, not rollbacks — you publish reversing business events
- Must be designed into the domain (refund, cancel, reverse) — some operations can't be undone
- Sagas are long-lived; need persistence and retry

## Trade-offs

| Upside | Downside |
| --- | --- |
| Service autonomy, no 2PC | Harder to reason about; compensations proliferate |

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Distributed transactions](../distributed-systems/distributed-transactions.md)
- [Outbox pattern](./outbox-pattern.md)
- [Orchestration vs. choreography](../integration/orchestration-vs-choreography.md)

## References

- Hector Garcia-Molina, Kenneth Salem, "Sagas" (1987)
- Chris Richardson, *Microservices Patterns* (2018)
