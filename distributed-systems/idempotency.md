# Idempotency

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Distributed Systems](./README.md)

The property that performing an operation multiple times has the same effect as performing it once. Prerequisite for safe retries in any distributed system.

## What it is

GET and PUT are idempotent by HTTP spec; POST usually isn't. You make POST idempotent by adding a client-supplied idempotency key + a server-side dedup check.

## Why it matters

Networks drop replies, clients retry, brokers redeliver. Without idempotency, you charge the card twice.

## Key ideas

- Idempotency key + unique index is the canonical implementation
- Absolute operations are idempotent; relative operations (increment) aren't
- Duration matters — how long do you remember the key?

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Achievement writes use set-if-not-exists as idempotency._
- [ ] Not yet implemented

## Related

- [Idempotent consumer](../patterns/idempotent-consumer.md)
- [Retry with backoff](../patterns/retry-with-backoff.md)
- [Reliability](../quality-attributes/reliability.md)

## References

- Stripe API idempotency docs — a well-documented real-world design
