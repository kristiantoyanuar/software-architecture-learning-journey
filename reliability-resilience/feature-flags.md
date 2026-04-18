# Feature flags

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Reliability & Resilience](./README.md)

A runtime toggle that enables or disables a code path without a redeploy. Decouple release from deploy, run A/B tests, roll out gradually, kill-switch problem features.

## What it is

Tools: LaunchDarkly, Unleash, OpenFeature, GrowthBook, Flagsmith. Four typical flag kinds:
- **Release flags** — short-lived, remove after full rollout
- **Ops flags** — kill switches
- **Experiment flags** — A/B tests
- **Permission flags** — entitlements

## Why it matters

Release != deploy. Once you can flip behavior without deploy, release risk drops dramatically and incident response gets much faster.

## Key ideas

- Sunset release flags — they become technical debt
- Test both paths in CI (flag on and flag off)
- Flag evaluation must be fast and fault-tolerant
- Audit changes — flags affect production behavior

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Canary deployment](./canary-deployment.md)
- [Deployability](../quality-attributes/deployability.md)

## References

- Pete Hodgson, "Feature Toggles" — martinfowler.com
