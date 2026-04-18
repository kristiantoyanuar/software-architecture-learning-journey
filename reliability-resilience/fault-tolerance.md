# Fault tolerance

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Reliability & Resilience](./README.md)

The ability of a system to continue operating correctly in the presence of faults — hardware failures, software bugs, network partitions, dependency outages.

## What it is

Techniques: redundancy (N+1, multi-AZ, multi-region), failover, replication, idempotent retries, compartmentalization via bulkheads, circuit breakers to contain cascading failure.

## Why it matters

"It works when everything's up" is not a useful property. Fault tolerance is what separates systems that have an SLA from systems that aspire to one.

## Key ideas

- Design for partial failure, not absolute failure
- Redundancy has to be in the failure domain you care about (zone, region, vendor)
- Practice failure: chaos engineering, game days, real failover drills

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase handles zonal redundancy implicitly._
- [ ] Not yet implemented

## Related

- [Circuit breaker](../patterns/circuit-breaker.md)
- [Bulkhead](../patterns/bulkhead.md)
- [Chaos engineering](./chaos-engineering.md)

## References

- *Release It!* — Nygard
- SRE Book
