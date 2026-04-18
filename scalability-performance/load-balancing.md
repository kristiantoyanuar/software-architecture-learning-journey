# Load balancing

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Scalability & Performance](./README.md)

Distribute incoming requests across multiple backend instances — by round-robin, least-connections, weighted, or consistent-hash algorithms.

## What it is

L4 (TCP/UDP, e.g. AWS NLB) vs L7 (HTTP-aware, e.g. AWS ALB, nginx, Envoy). L7 can route by path, header, or content; L4 is faster but blind.

## Why it matters

The first layer of horizontal scaling. Also where you place health checks, TLS termination, and sticky sessions when needed.

## Key ideas

- Health checks must exclude unhealthy instances fast
- Consistent hashing minimizes cache churn on rebalance
- Least-connections beats round-robin under variable request cost
- Global load balancing (geo-DNS, anycast) for multi-region

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Service discovery](../distributed-systems/service-discovery.md)
- [Stateless vs stateful](./stateless-vs-stateful.md)

## References

- GCP / AWS load balancer docs
