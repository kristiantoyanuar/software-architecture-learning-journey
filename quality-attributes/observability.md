# Observability (as a quality attribute)

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Quality Attributes](./README.md)

The ability to infer the internal state of the system from its external outputs — logs, metrics, traces — especially for states you didn't anticipate.

## What it is

Monitoring answers known questions. Observability lets you ask new ones. A property of instrumentation and data granularity as much as of tooling.

## Why it matters

At scale, every production incident is novel. You can't pre-register every alert. Observable systems let you debug what you didn't predict.

## Key ideas

- Structured logs, high-cardinality events
- Metrics, logs, traces — and how they correlate
- Cost vs. cardinality — not everything should be a metric tag

## Trade-offs

| Upside | Downside |
| --- | --- |
| Faster incident recovery | Storage, cost, alert fatigue |

## Implementation in my projects

- [ ] **Accel ERP** — _What can you answer from prod right now without shipping code?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _Cloud Logging + Functions; traces?_
- [ ] Not yet implemented

## Related

- [Observability category](../observability/)
- [Three pillars](../observability/three-pillars.md)
- [SLI/SLO/SLA](../observability/sli-slo-sla.md)

## References

- *Observability Engineering* — Majors, Fong-Jones, Miranda (2022)
