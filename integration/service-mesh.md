# Service mesh

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Integration](./README.md)

A dedicated infrastructure layer — typically sidecar proxies + a control plane — that handles service-to-service communication: mTLS, traffic policy, retries, telemetry, circuit breaking.

## What it is

Istio, Linkerd, Consul Connect, AWS App Mesh. Application code talks to localhost; the sidecar does the rest. Uniform across language stacks.

## Why it matters

Cross-cutting communication concerns (mTLS, retries, timeouts, tracing) get solved once in the mesh instead of N times in service code. At the cost of another layer to operate.

## Key ideas

- Data plane (Envoy proxies) + control plane (config, policy, cert issuance)
- Per-request tracing is essentially free once mesh is in place
- Ambient mesh trends reduce sidecar overhead
- Overkill for small stacks; transformative at scale

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Sidecar](../patterns/sidecar.md)
- [Ambassador](../patterns/ambassador.md)
- [API gateway](./api-gateway.md)

## References

- Istio / Linkerd docs
