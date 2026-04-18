# Elasticity

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Quality Attributes](./README.md)

The ability to quickly provision and de-provision resources in response to load, and ideally to pay only for what you use.

## What it is

Scalability is "can I add capacity?" Elasticity is "can I add and *remove* it fast enough to track demand?" A serverless function is elastic; a fixed-size fleet is not.

## Why it matters

Bursty, diurnal, or unpredictable workloads waste money under static provisioning and fall over under under-provisioning. Elasticity trades latency of scaling events for cost.

## Key ideas

- Scale-out latency (cold starts, warm pools)
- Autoscaling policies: reactive (metric thresholds) vs predictive
- Stateless services are easier to scale in either direction

## Trade-offs

| Upside | Downside |
| --- | --- |
| Cost-aligned with demand | Cold starts, complex autoscaling tuning |

## Implementation in my projects

- [ ] **Accel ERP** — _Autoscaling config on Cloud Run?_
- [ ] **Pertamina Dashboard** — _Cloud Functions scale automatically._
- [ ] **rf-board** — _Firebase Functions elasticity._
- [ ] Not yet implemented

## Related

- [Scalability](./scalability.md)
- [Auto-scaling](../cloud/auto-scaling.md)
- [Serverless trade-offs](../cloud/serverless-trade-offs.md)

## References

- AWS / GCP / Azure autoscaling docs
