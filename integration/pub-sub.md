# Pub/Sub

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Integration](./README.md)

Publishers emit messages to topics; any number of subscribers receive them independently. Fan-out by default.

## What it is

Google Cloud Pub/Sub, AWS SNS, NATS, Redis Pub/Sub, Kafka topics (in a sense). The core building block of event-driven architectures.

## Why it matters

Decouples senders from receivers completely — the publisher doesn't know (or care) who's listening. New subscribers can be added without changing anything upstream.

## Key ideas

- Topics + subscriptions; each subscription gets its own copy of messages
- Ordering: per-key typically; global ordering is expensive
- Retention: how long messages are kept if a subscriber is down
- At-least-once is standard; exactly-once is advertised more than it exists

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Eventarc → Functions; Firestore triggers are a form of pub/sub._
- [ ] Not yet implemented

## Related

- [Message queues](./message-queues.md)
- [Event streaming](./event-streaming.md)
- [Event-driven architecture](../architectural-styles/event-driven-architecture.md)

## References

- Google Cloud Pub/Sub docs
