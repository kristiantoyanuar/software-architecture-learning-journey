# Ambassador

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Patterns](./README.md)

A helper process that brokers a service's outbound calls to remote systems — handling retries, TLS, routing, and observability on behalf of the service.

## What it is

A specialized sidecar for outbound traffic. The service talks to `localhost`; the ambassador handles the rest.

## Why it matters

Centralizes client-side concerns (mTLS, retry policy, circuit-breaker state) so services don't reimplement them per language.

## Key ideas

- Inversion of client SDKs — the "smart client" becomes the ambassador
- Often realized by service-mesh data planes (Envoy)
- Overlaps conceptually with API gateway but on the *client* side

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Sidecar](./sidecar.md)
- [Service mesh](../integration/service-mesh.md)

## References

- Azure Architecture Center — Ambassador pattern
