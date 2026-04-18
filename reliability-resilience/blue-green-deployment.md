# Blue/green deployment

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Reliability & Resilience](./README.md)

Run two identical environments. One (blue) serves production; the other (green) hosts the new release. Cut traffic over atomically. If it breaks, cut back.

## What it is

The rollback mechanism is trivial: flip the router. The cost is running two environments for the duration of the switch.

## Why it matters

Zero-downtime deploys and fast rollbacks. The cheapest reliability upgrade a team can make once they outgrow in-place restarts.

## Key ideas

- Database migrations must be backward-compatible — blue and green must coexist
- Stateful connections (WebSockets, long polls) need drain handling
- Canary deployment is the lower-cost, finer-grained sibling

## Implementation in my projects

- [ ] Accel ERP — _Cloud Run revisions + traffic splitting give blue/green for free._
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase Hosting channels are blue/green-like._
- [ ] Not yet implemented

## Related

- [Canary deployment](./canary-deployment.md)
- [Deployability](../quality-attributes/deployability.md)
- [CI/CD](../deployment-devops/ci-cd.md)

## References

- Fowler, "BlueGreenDeployment" — martinfowler.com
