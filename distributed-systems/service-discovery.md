# Service discovery

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Distributed Systems](./README.md)

How a service finds the network address of another service — without hard-coded IPs or hostnames that change on every deploy.

## What it is

Two models:
- **Client-side discovery** — client queries a registry (Consul, Eureka), picks an instance, connects directly
- **Server-side discovery** — client hits a load balancer / API gateway that knows the registry

## Why it matters

In any dynamic environment (autoscaling, rolling deploy, failure replacement), the "address of service X" changes constantly. Discovery makes that invisible to callers.

## Key ideas

- DNS-based discovery is the simplest and often enough (Kubernetes services)
- Health checks are essential — a registered instance isn't necessarily healthy
- Service mesh data planes do this automatically

## Implementation in my projects

- [ ] Accel ERP — _Cloud Run URLs; Eureka; service mesh?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Service mesh](../integration/service-mesh.md)
- [API gateway](../integration/api-gateway.md)
- [Load balancing](../scalability-performance/load-balancing.md)

## References

- Sam Newman, *Building Microservices* (2nd ed., 2021)
