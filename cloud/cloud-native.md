# Cloud-native principles

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Cloud](./README.md)

Systems designed *for* the cloud, not just *on* it. CNCF definition: containers, microservices, immutable infrastructure, declarative APIs — enabling loosely-coupled systems that are resilient, manageable, observable.

## What it is

Not a checklist — a posture. Embrace elasticity, statelessness at the service, managed state. Use managed services; don't hand-roll infrastructure that's solved.

## Why it matters

Cloud-native systems match the cloud's operating model (ephemeral, horizontally-scaled, API-driven). Lift-and-shift workloads fight it and pay in cost and ops pain.

## Key ideas

- Design for failure (instances disappear)
- Externalize state
- Declarative over imperative ops
- Use the platform — don't reinvent managed services badly

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [12-factor app](./12-factor-app.md)
- [Stateless vs stateful](../scalability-performance/stateless-vs-stateful.md)

## References

- cncf.io — cloud-native definition
