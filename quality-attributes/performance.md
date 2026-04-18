# Performance

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Quality Attributes](./README.md)

How quickly the system responds and how much work it can do per unit time — usually expressed as latency percentiles and throughput.

## What it is

Two measures, often confused:
- **Latency** — time for one operation (p50, p95, p99, p99.9)
- **Throughput** — operations per second the system can sustain

## Why it matters

Performance is a feature users feel directly. Above some threshold it becomes a tax on every other attribute — slow systems are harder to scale, debug, and trust.

## Key ideas

- Measure percentiles, not averages — averages hide tail latency
- Performance budgets per operation
- Amdahl's / Gunther's laws — serial portions cap speedup
- Profile before optimizing; intuition is wrong

## Trade-offs

| Upside | Downside |
| --- | --- |
| Responsive UX, lower infra cost | Optimizations reduce clarity |

## Implementation in my projects

- [ ] **Accel ERP** — _Hot paths? Latency targets?_
- [ ] **Pertamina Dashboard** — _BigQuery cost/latency trade-off._
- [ ] **rf-board** — _Firestore read budget?_
- [ ] Not yet implemented

## Related

- [Scalability](./scalability.md)
- [Caching](../scalability-performance/caching.md)
- [Observability](../observability/)

## References

- *Designing Data-Intensive Applications* — Kleppmann, ch. 1
- *Systems Performance* — Brendan Gregg
