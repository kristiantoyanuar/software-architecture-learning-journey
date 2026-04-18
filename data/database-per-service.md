# Database per service

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Data](./README.md)

Each microservice owns its own database; no other service reads or writes it directly. Integration happens through the service's API or events.

## What it is

The structural counterpart to "own your data" in microservices. A shared DB across services is a distributed monolith in disguise.

## Why it matters

Shared databases couple services at their most brittle point — the schema. Any change requires coordination; any service can create hotspots for another.

## Key ideas

- No shared tables, no foreign keys across service boundaries
- Denormalize or replicate data where needed (eventual consistency)
- CDC / events for cross-service read models

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Microservices](../architectural-styles/microservices.md)
- [Bounded Context](../domain-driven-design/bounded-context.md)
- [CDC](./change-data-capture.md)
- [Distributed monolith (anti-pattern)](../anti-patterns/distributed-monolith.md)

## References

- Chris Richardson, *Microservices Patterns* (2018)
