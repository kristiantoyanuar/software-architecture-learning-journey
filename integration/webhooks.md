# Webhooks

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Integration](./README.md)

An HTTP callback: when something happens on System A, it POSTs a payload to a URL hosted by System B. Inverted integration — push instead of pull.

## What it is

The standard way SaaS systems notify external consumers of events (Stripe payments, GitHub pushes, etc.). Receiver exposes an endpoint; sender retries on failure.

## Why it matters

Cheaper than polling. Close to event-driven, without the broker infrastructure. But fraught with delivery semantics.

## Key ideas

- At-least-once — receivers must be idempotent
- Signature verification (HMAC) is non-optional
- Retry and back-off strategy belongs to the sender
- Downtime on receiver end → event loss or replay backlog

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase hooks for external integrations?_
- [ ] Not yet implemented

## Related

- [Idempotency](../distributed-systems/idempotency.md)
- [Pub/Sub](./pub-sub.md)
- [Retry with backoff](../patterns/retry-with-backoff.md)

## References

- Stripe webhooks guide (reference implementation)
