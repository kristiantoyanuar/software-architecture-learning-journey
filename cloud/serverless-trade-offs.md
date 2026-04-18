# Serverless trade-offs

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Cloud](./README.md)

When serverless is a great fit, and when it isn't.

## What it is

Great for: event-driven workloads, bursty/unpredictable traffic, small to medium services, low ops overhead, quick prototypes.

Less great for: sustained high QPS (per-invocation pricing dominates), low-latency hot paths (cold starts), long-running jobs (execution limits), complex local development.

## Why it matters

Serverless is often adopted by default on cloud-first teams. Knowing its weak spots prevents architecturally painful workarounds later.

## Key ideas

- Cold starts: mitigated by warm pools / provisioned concurrency, not eliminated
- Execution time and memory limits can force awkward splitting
- Vendor lock-in is moderate to high depending on event sources
- Observability is harder (no always-on process)

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase Functions — serverless throughout._
- [ ] Not yet implemented

## Related

- [Serverless architecture](../architectural-styles/serverless-architecture.md)
- [Elasticity](../quality-attributes/elasticity.md)
- [Auto-scaling](./auto-scaling.md)

## References

- Mike Roberts, "Serverless Architectures" — martinfowler.com
