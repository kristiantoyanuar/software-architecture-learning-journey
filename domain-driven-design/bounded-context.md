# Bounded Context

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Domain-Driven Design](./README.md)

An explicit boundary (linguistic, logical, and often deployable) within which a domain model is consistent — the same term can mean different things in different contexts, and that's OK as long as the boundary is visible.

## What it is

In one context, "Customer" might mean "anyone with an account." In another (billing), "anyone who has paid us money." DDD says: don't try to merge them into one universal `Customer` — let each context own its model.

## Why it matters

Forcing one universal model over the whole business is the single most common cause of domain-model collapse. Bounded contexts make the disagreements explicit and contained.

## Key ideas

- Context = linguistic + team + data + deployment boundary
- Microservice boundaries should follow bounded contexts, not the other way around
- Cross-context communication goes through context mapping (ACL, shared kernel, …)

## Implementation in my projects

- [ ] Accel ERP — _What are the natural bounded contexts? Are module boundaries aligned?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Context mapping](./context-mapping.md)
- [Ubiquitous language](./ubiquitous-language.md)
- [Microservices](../architectural-styles/microservices.md)
- [Anti-corruption layer](../patterns/anti-corruption-layer.md)
- [Conway's Law](../fundamentals/conway-law.md)

## References

- Eric Evans, *Domain-Driven Design* (2003)
