# Logging

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Observability](./README.md)

Discrete event records emitted by running code. The debugging signal with the highest information density — and the highest cost.

## What it is

Structured JSON logs, keyed by a schema. Shipped to a central aggregator (Loki, Elasticsearch, Cloud Logging, Datadog). Queryable by fields, correlated by request ID.

## Why it matters

Unstructured logs are grep-only. Structured logs are a database. The difference shows up the first time you're oncall at 2am.

## Key ideas

- Log levels used consistently (INFO is not DEBUG)
- Never log secrets or PII
- Correlate via request/trace ID in every log line
- Sample at source when volume is too high — cost is real

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Cloud Logging; structured JSON from Functions._
- [ ] Not yet implemented

## Related

- [Three pillars](./three-pillars.md)
- [Distributed tracing](./distributed-tracing.md)

## References

- "The twelve-factor app" — factor XI: Logs
