# Anti-corruption layer

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Patterns](./README.md)

A translation layer between two bounded contexts (or between your domain and a foreign system) that prevents alien concepts and terminology from contaminating your model.

## What it is

Evans (DDD, 2003). When integrating with a legacy system, a payment processor, or a partner API, you wrap it with an adapter that maps its vocabulary into yours.

## Why it matters

Without one, the foreign model bleeds into your domain — your `Customer` ends up with fields that only make sense to the legacy system, and refactoring becomes impossible.

## Key ideas

- Translate both directions (your ↔ theirs)
- Owns the integration logic, including retries, idempotency, shape mapping
- A form of the Facade + Adapter patterns scaled to a subsystem

## Implementation in my projects

- [ ] Accel ERP — _SAP / external system integrations?_
- [ ] Pertamina Dashboard — _SAP data ingestion — prime ACL candidate._
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Bounded Context](../domain-driven-design/bounded-context.md)
- [Context Mapping](../domain-driven-design/context-mapping.md)
- [Strangler Fig](./strangler-fig.md)

## References

- Eric Evans, *Domain-Driven Design* (2003)
