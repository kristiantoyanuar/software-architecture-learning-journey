# Distributed tracing

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Observability](./README.md)

A trace is the causally-related set of operations (spans) triggered by a single request across multiple services. The standard way to see where time is actually spent.

## What it is

W3C Trace Context propagates `traceparent` / `tracestate` headers across HTTP/RPC/async boundaries. Each span records operation, timing, and parent link. Visualized as a flame graph.

## Why it matters

In a distributed system, "why is this endpoint slow?" has no answer without tracing. Logs show activity; traces show causality.

## Key ideas

- Propagate trace context *everywhere*, including async jobs and message queues
- Sample — full tracing at high volume is cost-prohibitive
- Correlate with logs via trace/span IDs
- OpenTelemetry is the de facto standard

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [OpenTelemetry](./opentelemetry.md)
- [Three pillars](./three-pillars.md)

## References

- W3C Trace Context spec
- Google Dapper paper (2010)
