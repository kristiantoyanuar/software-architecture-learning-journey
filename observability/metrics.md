# Metrics

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Observability](./README.md)

Numeric measurements aggregated over time — latencies, error rates, queue depths, throughput. The signal you alert on.

## What it is

Types:
- **Counter** — monotonic increment (`http_requests_total`)
- **Gauge** — a value that goes up and down (`queue_size`)
- **Histogram / Summary** — distribution (latency percentiles)

Stored in Prometheus, Cloud Monitoring, Datadog; visualized in Grafana.

## Why it matters

Logs tell you *what* happened; metrics tell you *how often*. Dashboards and alerts live on metrics.

## Key ideas

- USE method: Utilization, Saturation, Errors (for resources)
- RED method: Rate, Errors, Duration (for services)
- Four Golden Signals: latency, traffic, errors, saturation
- Cardinality is the cost driver — don't use high-cardinality IDs as labels

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Three pillars](./three-pillars.md)
- [SLI / SLO / SLA](./sli-slo-sla.md)

## References

- Brendan Gregg — USE method
- SRE Book ch. 6 — Four Golden Signals
