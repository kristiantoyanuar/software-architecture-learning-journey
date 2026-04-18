# Microservices

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Architectural Styles](./README.md)

A system composed of small, independently deployable services, each owning a bounded slice of the domain and its data — communicating over the network.

## What it is

Newman's working definition: independently deployable services modeled around a business domain. Each service owns its data store and can be built, tested, and released on its own cadence.

## Why it matters

Solves organizational and scaling problems — at the cost of distributed-systems problems. Not a default; a response to specific pressures (team size, independent scaling, polyglot stacks).

## Key ideas

- Service boundary = bounded context (Conway's Law is non-optional)
- Data ownership — no shared databases
- Async-first communication reduces coupling
- Requires mature ops: observability, CI/CD, service discovery, mesh

## Trade-offs

| Upside | Downside |
| --- | --- |
| Independent deploy/scale, team autonomy | Distribution tax: latency, consistency, ops cost |

## Implementation in my projects

- [ ] Accel ERP — _How many services? Where are boundaries?_
- [ ] Pertamina Dashboard
- [ ] rf-board — _Not really microservices; Functions are thin event handlers._
- [ ] Not yet implemented

## Related

- [Modular monolith](./modular-monolith.md) — often the better starting point
- [Service-oriented architecture](./service-oriented-architecture.md)
- [Bounded Context](../domain-driven-design/bounded-context.md)
- [Distributed monolith (anti-pattern)](../anti-patterns/distributed-monolith.md)

## References

- Sam Newman, *Building Microservices* (2nd ed., 2021)
- Chris Richardson, *Microservices Patterns* (2018)
