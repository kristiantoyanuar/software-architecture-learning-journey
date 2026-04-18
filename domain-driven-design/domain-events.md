# Domain events

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Domain-Driven Design](./README.md)

A named, immutable record of something meaningful that happened in the domain — published so that other parts of the system can react without the publisher knowing about them.

## What it is

Past tense: `OrderPlaced`, `PaymentReceived`, `InvoiceFinalized`. Contain the data needed for downstream work. The domain object's way of saying "this happened."

## Why it matters

Let you decouple cross-aggregate reactions, drive read-model projections, and integrate across bounded contexts — all without the originating code knowing who cares.

## Key ideas

- Domain events ≠ integration events (but they often fan out to them via the outbox)
- Immutable, past-tense, self-contained
- Naming matters — events are part of the ubiquitous language

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firestore trigger events function as domain events._
- [ ] Not yet implemented

## Related

- [Event Sourcing](../patterns/event-sourcing.md)
- [CQRS](../patterns/cqrs.md)
- [Outbox pattern](../patterns/outbox-pattern.md)
- [Event-driven architecture](../architectural-styles/event-driven-architecture.md)

## References

- Vaughn Vernon, *Implementing DDD* (2013)
