# Synchronous vs asynchronous

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Integration](./README.md)

Sync: caller blocks until callee responds. Async: caller dispatches and continues; response (if any) arrives later by callback, polling, or event.

## What it is

The integration-style axis with the biggest downstream consequences. Sync = request/response over HTTP/gRPC. Async = messages, events, queues.

## Why it matters

Sync coupling propagates failures: if B is down, A fails too. Async coupling buys resilience at the cost of complexity (eventual consistency, correlation, observability).

## Key ideas

- Default to async between bounded contexts; sync within
- User-facing flows often need sync at the edges; the fan-out can still be async
- Async doesn't mean "fire and forget" — it means you handle the response differently

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Orchestration vs choreography](./orchestration-vs-choreography.md)
- [Event-driven architecture](../architectural-styles/event-driven-architecture.md)
- [Circuit breaker](../patterns/circuit-breaker.md)

## References

- Newman, *Building Microservices*
