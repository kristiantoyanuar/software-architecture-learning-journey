# Deployability

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Quality Attributes](./README.md)

How easily a new version of the system can be put into production — safely, quickly, and often.

## What it is

Measured by lead time for changes, deployment frequency, change-failure rate, and mean time to recovery (the DORA metrics). A property of the architecture, the pipeline, and the org.

## Why it matters

Slow deploys compound risk (big batches), slow feedback (late bug discovery), and slow response (incidents take longer to fix).

## Key ideas

- Small, frequent deploys reduce risk
- Blue/green, canary, feature flags as de-risking tools
- Zero-downtime schema changes
- Deploy boundary = team autonomy boundary (see Conway's Law)

## Trade-offs

| Upside | Downside |
| --- | --- |
| Faster iteration, lower blast radius | Pipeline investment upfront |

## Implementation in my projects

- [ ] **Accel ERP** — _Lead time? Deploy frequency?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _Firebase deploy flow._
- [ ] Not yet implemented

## Related

- [CI/CD](../deployment-devops/ci-cd.md)
- [Blue/green deployment](../reliability-resilience/blue-green-deployment.md)
- [Canary deployment](../reliability-resilience/canary-deployment.md)
- [Feature flags](../reliability-resilience/feature-flags.md)

## References

- *Accelerate* — Forsgren, Humble, Kim
