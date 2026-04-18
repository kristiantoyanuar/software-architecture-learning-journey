# Outbox pattern

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Patterns](./README.md)

Atomically persist domain state and the events it produces by writing both to the same local transaction — a separate "outbox" table — and publishing the events asynchronously from there.

## What it is

Solves the dual-write problem: "write to DB and publish to Kafka" is two systems, no shared transaction, so any crash between the two loses an event (or emits a ghost).

## Why it matters

Without it, event-driven systems quietly lose or duplicate events. With it, you get at-least-once delivery by leveraging the DB's transaction guarantees.

## Key ideas

- Write both the business change and the event row in one local TX
- A relay polls or uses CDC to publish events from the outbox
- Consumers must be idempotent (duplicates *will* happen)

## Trade-offs

| Upside | Downside |
| --- | --- |
| No lost events | Extra table, relay, consumer idempotency required |

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Idempotent consumer](./idempotent-consumer.md)
- [Change Data Capture](../data/change-data-capture.md)
- [Saga pattern](./saga-pattern.md)

## References

- Chris Richardson, *Microservices Patterns* (2018), ch. 3
