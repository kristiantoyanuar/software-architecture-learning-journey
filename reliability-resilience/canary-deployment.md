# Canary deployment

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Reliability & Resilience](./README.md)

Release a new version to a small percentage of traffic first, watch the signals, gradually expand if metrics hold — abort if they don't.

## What it is

Same deploy split differently: 1% → 10% → 50% → 100%, gated by automated checks on error rate, latency, business KPIs.

## Why it matters

Blue/green catches only total failures. Canary catches subtle regressions (tail latency, specific-cohort breakage) that only surface under real traffic.

## Key ideas

- Signals that matter: error rate, latency, business KPI, log-level anomalies
- Automated rollback on metric regression
- Subset by user (sticky), not random, to keep UX coherent
- Works best with per-endpoint SLOs

## Implementation in my projects

- [ ] Accel ERP — _Cloud Run traffic split for canary._
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Blue/green deployment](./blue-green-deployment.md)
- [Feature flags](./feature-flags.md)
- [SLI / SLO / SLA](../observability/sli-slo-sla.md)

## References

- Google SRE Book — release engineering
