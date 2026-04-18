# Death Star architecture

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Anti-patterns](./README.md)

A microservices dependency graph so dense that visualizing it looks like the Death Star — or one of those terrifying screenshots of Netflix's / Amazon's service mesh circa 2014.

## What it is

Every service talks to nearly every other. No clear layering, no boundary contexts, no edges you can cut without breaking multiple services.

## Why it matters

At that topology, a single service change's blast radius is effectively the whole system. You lose every benefit microservices were supposed to provide.

## Key ideas

- Service mesh visualization will surface this ruthlessly
- Usually a symptom of skipping strategic DDD before splitting
- Restore layering: domain modules, API boundaries, async decoupling
- Acceptable for mature orgs with the ops muscle; fatal for others

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Distributed monolith](./distributed-monolith.md)
- [Microservices](../architectural-styles/microservices.md)
- [Bounded Context](../domain-driven-design/bounded-context.md)

## References

- Netflix / Amazon architecture diagrams (various public talks)
