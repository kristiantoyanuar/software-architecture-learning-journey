# Async processing

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Scalability & Performance](./README.md)

Move work out of the request/response path: the user gets an acknowledgment immediately; the expensive work happens behind the scenes, reported back via polling, webhook, or event.

## What it is

Background job systems (Sidekiq, Celery, Cloud Tasks, Cloud Functions with Pub/Sub triggers). Essential for anything that takes >1s, calls third-party APIs, or fans out.

## Why it matters

Synchronous APIs must complete within a timeout budget. Async lets the user move on while the slow work continues, and lets the system absorb bursty load.

## Key ideas

- Job idempotency is non-negotiable
- Dead-letter queues for poison messages
- Progress/status endpoints for UX
- Deduplication keys for retried submissions

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _Cloud Functions + Cloud Scheduler for pipelines._
- [ ] rf-board — _Firebase Functions handle async work._
- [ ] Not yet implemented

## Related

- [Message queues](../integration/message-queues.md)
- [Idempotent consumer](../patterns/idempotent-consumer.md)
- [Backpressure](./backpressure.md)

## References

- Twelve-Factor App — factor IX: Disposability
