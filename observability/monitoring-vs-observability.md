# Monitoring vs observability

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Observability](./README.md)

Monitoring watches for known failure modes. Observability lets you investigate unknown ones — especially combinations you didn't pre-register.

## What it is

Monitoring: pre-defined dashboards and alerts. You decided in advance what "broken" looks like. Observability: high-cardinality, queryable telemetry that supports ad-hoc questions during incidents.

## Why it matters

Complex systems fail in novel ways. Monitoring covers the known; observability covers the unknown. You need both, not one or the other.

## Key ideas

- High-cardinality data is the key observability enabler
- Alerts are symptoms to investigate; dashboards are starting points
- Structured events with many attributes beat three pre-aggregated metrics

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Three pillars](./three-pillars.md)
- [SLI / SLO / SLA](./sli-slo-sla.md)

## References

- *Observability Engineering* — Majors et al.
