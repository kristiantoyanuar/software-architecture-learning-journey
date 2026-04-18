# Reliability

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Quality Attributes](./README.md)

The probability that the system performs correctly over a time interval — it's up, and it's producing correct results.

## What it is

Reliability > availability. An endpoint that returns HTTP 200 with wrong data is available but unreliable.

## Why it matters

Users forgive slow. They remember wrong. Correctness under failure conditions is the hardest and most under-budgeted quality attribute.

## Key ideas

- MTBF (mean time between failures), MTTR (mean time to recovery)
- Failures are statistically inevitable at scale — design for them
- Idempotency and exactly-once semantics as reliability tools

## Trade-offs

| Upside | Downside |
| --- | --- |
| User trust | Verification cost (tests, contracts, chaos) |

## Implementation in my projects

- [ ] **Accel ERP** — _Where would a silent error be catastrophic?_
- [ ] **Pertamina Dashboard** — _Data pipeline correctness checks?_
- [ ] **rf-board** — _Ranking/ELO correctness across retries?_
- [ ] Not yet implemented

## Related

- [Availability](./availability.md)
- [Fault tolerance](../reliability-resilience/fault-tolerance.md)
- [Idempotency](../distributed-systems/idempotency.md)
- [Chaos engineering](../reliability-resilience/chaos-engineering.md)

## References

- Google SRE Book
- *Release It!* — Nygard
