# CI/CD

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Deployment & DevOps](./README.md)

- **CI** — Continuous Integration: every commit runs the build + tests against `main`.
- **CD** — Continuous Delivery (deploy is one click) or Continuous Deployment (deploy is automatic).

## What it is

Pipelines: source → build → test → artifact → deploy → verify. Tools: GitHub Actions, GitLab CI, CircleCI, Cloud Build, Jenkins, Buildkite.

## Why it matters

Deployment frequency and lead time are the two DORA metrics most tightly correlated with software-delivery performance. CI/CD is the practice that moves them.

## Key ideas

- Small, frequent changes are safer than big infrequent ones
- The pipeline is production infrastructure — test it, version it, monitor it
- Every commit should produce an artifact that could ship
- Secret injection at pipeline time, not in the repo

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _GitHub Actions; Firebase deploy in CI._
- [ ] Not yet implemented

## Related

- [Deployability](../quality-attributes/deployability.md)
- [Blue/green, Canary, Feature flags](../reliability-resilience/)
- [Infrastructure as Code](./infrastructure-as-code.md)

## References

- *Continuous Delivery* — Humble & Farley (2010)
- *Accelerate* — Forsgren, Humble, Kim
