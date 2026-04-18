# Availability

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Quality Attributes](./README.md)

The fraction of time the system is operational and reachable — usually stated as nines: 99.9% ≈ 8.76 hrs downtime/year, 99.99% ≈ 52 min/year.

## What it is

A ratio: `uptime / (uptime + downtime)` over a window. Includes planned and unplanned downtime unless the SLA excludes maintenance windows.

## Why it matters

Each extra nine is ~10× the cost and complexity. Picking the right number of nines — and no more — is one of the highest-leverage architectural choices.

## Key ideas

- Redundancy, failover, graceful degradation
- Availability ≠ reliability (a flaky service can be "available" but wrong)
- Dependent service availability multiplies (99.9% × 99.9% = 99.8%)

## Trade-offs

| Upside | Downside |
| --- | --- |
| Trust, revenue protection | Cost, complexity, CAP compromises |

## Implementation in my projects

- [ ] **Accel ERP** — _Target SLA?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _Relies on Firebase SLAs._
- [ ] Not yet implemented

## Related

- [Reliability](./reliability.md)
- [CAP Theorem](../distributed-systems/cap-theorem.md)
- [Fault tolerance](../reliability-resilience/fault-tolerance.md)
- [SLI/SLO/SLA](../observability/sli-slo-sla.md)

## References

- Google SRE Book, ch. 3–4
