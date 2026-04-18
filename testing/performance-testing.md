# Performance testing

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Testing](./README.md)

Tests that validate how the system behaves under load: does latency hold? does throughput scale? where does it break?

## What it is

Kinds:
- **Load** — expected traffic
- **Stress** — beyond expected, find the breaking point
- **Soak** — steady load over long duration, find leaks
- **Spike** — sudden burst, measure recovery

Tools: k6, Locust, JMeter, Gatling.

## Why it matters

The only way to know you can handle the traffic you expect is to simulate it. Production is a bad place to discover the answer.

## Key ideas

- Test in a production-like environment; results from dev lie
- Warm up before measuring
- Measure percentiles (p50, p95, p99), not averages
- Start with SLOs as pass/fail criteria

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Performance (QA)](../quality-attributes/performance.md)
- [Backpressure](../scalability-performance/backpressure.md)
- [SLI / SLO / SLA](../observability/sli-slo-sla.md)

## References

- k6 / Locust docs
