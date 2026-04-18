# Backends for Frontends (BFF)

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Patterns](./README.md)

A dedicated backend per frontend experience (web, iOS, Android, third-party API), each shaped for that client's specific needs — instead of one general-purpose API everyone argues over.

## What it is

Phil Calçado / SoundCloud. Each BFF is a thin aggregator/translator over shared domain services, optimized for its client's payload shape, auth model, and latency budget.

## Why it matters

A single API becomes the lowest-common-denominator compromise. BFFs let each client iterate without fighting other clients for API surface.

## Key ideas

- BFFs are owned by the client team, not a shared API team
- Don't put business logic in the BFF — aggregation and shaping only
- Overlaps with GraphQL gateways and API gateways

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Next.js API routes arguably act as a BFF for the web client._
- [ ] Not yet implemented

## Related

- [API gateway](../integration/api-gateway.md)
- [GraphQL](../integration/graphql.md)
- [Micro-frontends](../frontend-architecture/micro-frontends.md)

## References

- Sam Newman, "Backends for Frontends" (samnewman.io)
