# Event-driven architecture (EDA)

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Architectural Styles](./README.md)

Services communicate by producing and consuming events (facts about things that happened) on a shared broker, rather than calling each other synchronously.

## What it is

Two main topologies:
- **Broker (choreography)** — services listen and decide independently
- **Mediator (orchestration)** — a coordinator drives the flow

## Why it matters

Decouples producers from consumers in time and knowledge — producers don't know who listens. Scales well and handles async workloads naturally; harder to reason about end-to-end.

## Key ideas

- Events are immutable, named in past tense
- Eventual consistency is the default
- Idempotency and ordering are your problems, not the broker's
- Observability (correlation IDs, tracing) is essential

## Trade-offs

| Upside | Downside |
| --- | --- |
| Decoupling, scale, resilience | Debuggability, ordering, schema evolution |

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Eventarc + Firestore triggers for notifications, achievements, feed._
- [ ] Not yet implemented

## Related

- [Event Sourcing](../patterns/event-sourcing.md)
- [CQRS](../patterns/cqrs.md)
- [Pub/Sub](../integration/pub-sub.md)
- [Event streaming](../integration/event-streaming.md)
- [Orchestration vs choreography](../integration/orchestration-vs-choreography.md)

## References

- *Fundamentals of Software Architecture* — ch. 14
- Gregor Hohpe, "Enterprise Integration Patterns"
