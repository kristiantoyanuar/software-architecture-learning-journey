# Service-oriented architecture (SOA)

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Architectural Styles](./README.md)

The pre-microservices enterprise style: coarse-grained services, often around a centralized Enterprise Service Bus (ESB), integrating siloed systems across an organization.

## What it is

Peaked in the 2000s. Standards-heavy (SOAP, WS-*), governance-heavy, broker-mediated. Microservices can be seen as SOA minus the ESB, minus the WS-* stack, plus better DevOps.

## Why it matters

Many enterprises still run on SOA. Knowing what it is (and what went wrong) helps you avoid re-inventing it under a trendier name.

## Key ideas

- Coarse-grained business services
- Centralized ESB for orchestration, transformation, routing
- Strong contracts (WSDL), weak autonomy
- "Smart pipes, dumb endpoints" — microservices flipped this

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _SAP integration often reflects SOA legacy._
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Microservices](./microservices.md)
- [API gateway](../integration/api-gateway.md)
- [Service mesh](../integration/service-mesh.md)

## References

- Thomas Erl, *SOA Principles of Service Design*
