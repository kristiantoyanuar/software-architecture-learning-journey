# SLI / SLO / SLA

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Observability](./README.md)

- **SLI** — Service Level Indicator: a metric you measure (p99 latency, success rate)
- **SLO** — Service Level Objective: the target for that metric (99.9% of requests under 200ms)
- **SLA** — Service Level Agreement: the contractual commitment, with remedies on breach

## What it is

SRE-derived. SLOs set your error budget: the amount of failure you're allowed before you stop shipping and fix things.

## Why it matters

Reliability without targets is a cost center. With targets, you can measure whether reliability work is paying off — and when to stop.

## Key ideas

- SLI > SLO > SLA (SLA weaker than SLO, intentionally)
- Pick SLIs that correlate with user experience, not internal metrics
- Error budget policy: what actually happens when you breach?

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Availability](../quality-attributes/availability.md)
- [Metrics](./metrics.md)

## References

- Google SRE Book, ch. 4
