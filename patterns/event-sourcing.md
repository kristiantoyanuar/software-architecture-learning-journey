# Event Sourcing

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Patterns](./README.md)

Store every change to application state as an immutable event; derive current state by replaying the log.

## What it is

The source of truth is the event stream. Aggregates are rebuilt from their events. Projections (read models) are derived views.

## Why it matters

Full audit trail, temporal queries ("what did it look like last Tuesday?"), and natural fit with event-driven systems. The cost is a fundamentally different programming model.

## Key ideas

- Events are facts — past tense, immutable
- Snapshots to avoid replaying from genesis
- Schema evolution of events is a long-tail problem
- Not the same as "we emit events" — the events *are* the state

## Trade-offs

| Upside | Downside |
| --- | --- |
| Audit, replay, temporal queries | Steep learning curve, migrations are hard |

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [CQRS](./cqrs.md)
- [Event-driven architecture](../architectural-styles/event-driven-architecture.md)
- [Change Data Capture](../data/change-data-capture.md)

## References

- Greg Young on Event Sourcing (talks, 2014+)
- Vaughn Vernon, *Implementing DDD*
