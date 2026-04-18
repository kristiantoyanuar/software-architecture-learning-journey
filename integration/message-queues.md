# Message queues

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Integration](./README.md)

A middleware component that decouples producers from consumers: producers append messages to a queue, consumers pull and process them independently.

## What it is

RabbitMQ, ActiveMQ, Amazon SQS, Google Cloud Tasks. Typically point-to-point (one consumer per message) with dead-letter queues for poison messages.

## Why it matters

Smooths bursty load, decouples lifecycles, makes retries manageable. The foundation under most async workflow systems.

## Key ideas

- At-least-once is typical; consumer idempotency is required
- Dead-letter queue for messages that fail repeatedly
- FIFO vs standard; strict ordering has scale cost

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _Pub/Sub or Cloud Tasks?_
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Pub/Sub](./pub-sub.md)
- [Event streaming](./event-streaming.md)
- [Idempotent consumer](../patterns/idempotent-consumer.md)

## References

- *Enterprise Integration Patterns* — Hohpe & Woolf
