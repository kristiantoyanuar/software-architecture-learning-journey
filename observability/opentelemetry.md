# OpenTelemetry

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Observability](./README.md)

A CNCF open standard for collecting traces, metrics, and logs — with vendor-neutral SDKs, collectors, and wire formats (OTLP).

## What it is

SDKs (per language) → OTel Collector → any backend (Jaeger, Prometheus, Datadog, Honeycomb, Cloud providers). Decouples instrumentation code from observability vendor choice.

## Why it matters

The end of vendor lock-in on telemetry. Instrument once; swap backends without touching code. Now the de facto standard.

## Key ideas

- Auto-instrumentation for popular frameworks; manual for domain-specific
- Collector can process, filter, sample, batch, and fan out
- Semantic conventions give consistent attribute names across services

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Distributed tracing](./distributed-tracing.md)
- [Three pillars](./three-pillars.md)

## References

- opentelemetry.io
