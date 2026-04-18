# Three pillars of observability

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Observability](./README.md)

Logs, metrics, and traces — the three primary signal types you instrument into a running system. Modern practice adds events (high-cardinality structured records) as a fourth.

## What it is

- **Logs** — discrete, time-stamped records of what happened. Structured preferred.
- **Metrics** — numeric measurements aggregated over time (counters, gauges, histograms).
- **Traces** — spans connecting a request's journey across services.

## Why it matters

Each pillar answers different questions. You need all three (plus correlation across them) to debug production incidents you didn't anticipate.

## Key ideas

- Logs are expensive at scale — structure them, sample them, route them
- Metrics are cheap; cardinality is the hidden cost
- Traces tie the other two together — correlation IDs everywhere
- "Observability" goes further than "three pillars" — Honeycomb makes the case for high-cardinality events as the primary signal

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Cloud Logging; no tracing setup._
- [ ] Not yet implemented

## Related

- [Logging](./logging.md)
- [Metrics](./metrics.md)
- [Distributed tracing](./distributed-tracing.md)
- [OpenTelemetry](./opentelemetry.md)

## References

- *Observability Engineering* — Majors, Fong-Jones, Miranda (2022)
