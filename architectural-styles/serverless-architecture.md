# Serverless architecture

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Architectural Styles](./README.md)

Applications composed of managed, event-triggered, short-lived functions (FaaS) and managed backing services — with no server provisioning and fine-grained usage-based billing.

## What it is

Not "no servers" — no *managed* servers. You hand the runtime a function; the platform handles scale, patching, HA. Strong fit with event-driven architecture.

## Why it matters

Low ops overhead and strong elasticity at low-to-medium scale. At high scale, cold starts, execution limits, and per-invocation pricing start to bite.

## Key ideas

- Stateless, short-lived invocations
- Cold starts and warm pools
- State lives in managed services (Firestore, DynamoDB, Cloud SQL)
- Vendor lock-in is real — mitigable, not eliminable

## Trade-offs

| Upside | Downside |
| --- | --- |
| Zero idle cost, auto-scale | Cold starts, per-invocation ceiling, limited local dev |

## Implementation in my projects

- [ ] Accel ERP — _Cloud Run is serverless-adjacent._
- [ ] Pertamina Dashboard — _Cloud Functions._
- [ ] rf-board — _Firebase Functions for all backend logic._
- [ ] Not yet implemented

## Related

- [Serverless trade-offs](../cloud/serverless-trade-offs.md)
- [Event-driven architecture](./event-driven-architecture.md)
- [Elasticity](../quality-attributes/elasticity.md)

## References

- Mike Roberts, "Serverless Architectures" — martinfowler.com
