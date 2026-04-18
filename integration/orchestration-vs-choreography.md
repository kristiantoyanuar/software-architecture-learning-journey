# Orchestration vs choreography

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Integration](./README.md)

Two ways of coordinating multi-service workflows. Orchestration has a central brain. Choreography has each service listening for events and deciding independently.

## What it is

- **Orchestration** — a coordinator (Temporal, Camunda, Step Functions, custom) tells each service what to do in sequence
- **Choreography** — services publish and subscribe to events; the workflow is emergent

## Why it matters

Orchestration is easier to observe and change. Choreography is more decoupled but harder to trace end-to-end. Real systems often mix both.

## Key ideas

- Orchestration for long-lived, complex workflows (approvals, fulfillment)
- Choreography for loose reactions (send welcome email, update search index)
- "Where does the business logic live?" is the key question

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Event handlers on Firestore triggers = choreography._
- [ ] Not yet implemented

## Related

- [Saga pattern](../patterns/saga-pattern.md)
- [Event-driven architecture](../architectural-styles/event-driven-architecture.md)
- [Sync vs async](./sync-vs-async.md)

## References

- Chris Richardson, *Microservices Patterns* (2018)
