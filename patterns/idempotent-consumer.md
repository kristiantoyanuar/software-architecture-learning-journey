# Idempotent consumer

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Patterns](./README.md)

A consumer that produces the same effect when processing the same message once or many times — a prerequisite for safe retries in any distributed system.

## What it is

Implementation techniques: track processed message IDs in a persistent set, use conditional writes keyed on the message ID, or design operations to be naturally idempotent (absolute not relative updates).

## Why it matters

Most message brokers guarantee at-least-once, not exactly-once. Without idempotency, retries corrupt state.

## Key ideas

- Store processed IDs with TTL appropriate to redelivery window
- Natural idempotency ("set balance to X") > synthetic dedup ("add 50")
- Idempotency key + unique index beats application-level checks

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _Pipeline retries need this._
- [ ] rf-board — _Achievement awards use doc-existence check as idempotency._
- [ ] Not yet implemented

## Related

- [Idempotency (general)](../distributed-systems/idempotency.md)
- [Outbox pattern](./outbox-pattern.md)
- [Retry with backoff](./retry-with-backoff.md)

## References

- Enterprise Integration Patterns — Idempotent Receiver
