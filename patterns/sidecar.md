# Sidecar

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Patterns](./README.md)

A secondary process deployed alongside a primary service, sharing its lifecycle and local network — used to factor out cross-cutting concerns (logging, TLS, service mesh proxy) without linking them into the service binary.

## What it is

In Kubernetes, a second container in the same pod. Classic examples: Envoy proxy (Istio/Linkerd), log shipper (Fluent Bit), secret mounter.

## Why it matters

Lets you evolve cross-cutting infrastructure (observability, security, traffic policy) independently of the service language or framework — one sidecar fits polyglot services.

## Key ideas

- Shared network namespace / localhost
- Independent lifecycle per restart but co-located deploy
- Trend toward node-level shared agents to reduce sidecar overhead

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Service mesh](../integration/service-mesh.md)
- [Ambassador](./ambassador.md)
- [Kubernetes](../deployment-devops/kubernetes.md)

## References

- Azure Architecture Center — Sidecar pattern
