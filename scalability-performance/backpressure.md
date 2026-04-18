# Backpressure

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Scalability & Performance](./README.md)

A mechanism for a slow consumer to signal a fast producer to slow down — instead of letting queues grow unboundedly and fall over.

## What it is

Reactive Streams, TCP windowing, bounded queues with rejection, token-based flow control. Whenever two components produce/consume at independent rates, something has to give.

## Why it matters

Without backpressure, a bottleneck quietly accumulates until memory runs out or latency tanks. With it, the system degrades predictably.

## Key ideas

- Pull vs push with demand signaling
- Bounded queues — unbounded queues are a latent bug
- Fail fast (shed load) beats fail slow (queue forever)
- Pair with rate limiting at the edge

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Rate limiting](./rate-limiting.md)
- [Async processing](./async-processing.md)
- [Stream processing](./stream-processing.md)

## References

- reactive-streams.org
- *Release It!* — Nygard
