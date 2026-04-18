# API gateway

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Integration](./README.md)

A single entry point that sits in front of internal services and handles cross-cutting concerns: routing, auth, rate limiting, request/response shaping, TLS termination.

## What it is

Kong, Apigee, AWS API Gateway, Google Cloud API Gateway, Tyk, nginx as a poor-man's version. Terminates external traffic so internal services don't have to each reinvent these concerns.

## Why it matters

Without one, each service re-implements auth, rate-limiting, logging. The gateway centralizes the edge — at the cost of becoming a bottleneck and SPOF if mis-run.

## Key ideas

- Don't put business logic in the gateway — routing/transformation only
- Can morph into a BFF; know which you're building
- Kept lean, it's a clear win; bloated, it becomes a new monolith

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase Hosting + Functions rewrites act as a light gateway._
- [ ] Not yet implemented

## Related

- [Service mesh](./service-mesh.md)
- [Backends for Frontends](../patterns/backends-for-frontends.md)
- [Rate limiting](../scalability-performance/rate-limiting.md)

## References

- *Building Microservices* — Newman (2nd ed., 2021)
