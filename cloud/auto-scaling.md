# Auto-scaling

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Cloud](./README.md)

Automatically adjust the number of instances (or allocated resources) based on load — traffic, queue depth, CPU, custom metrics.

## What it is

Horizontal (add/remove instances) and vertical (resize). Reactive (metric threshold), scheduled (known peaks), predictive (ML-based forecasting).

## Why it matters

Matches cost to demand. Without it, you either under-provision (fall over during peaks) or over-provision (pay for idle all the time).

## Key ideas

- Scale-out is usually fast; scale-in should be conservative (avoid flapping)
- Cooldown periods to prevent oscillation
- Choose the right signal: request rate, queue depth, and custom KPIs often beat CPU
- Warm pool / provisioned concurrency to hide cold starts

## Implementation in my projects

- [ ] Accel ERP — _Cloud Run auto-scales to zero and back._
- [ ] Pertamina Dashboard
- [ ] rf-board — _Functions auto-scale per event._
- [ ] Not yet implemented

## Related

- [Elasticity](../quality-attributes/elasticity.md)
- [Serverless trade-offs](./serverless-trade-offs.md)

## References

- AWS / GCP auto-scaling docs
