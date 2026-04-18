# Service models (IaaS / PaaS / SaaS / FaaS)

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Cloud](./README.md)

The ladder of cloud abstraction — each rung hides more infrastructure at the cost of control and portability.

## What it is

- **IaaS** — VMs, block storage, networks (EC2, GCE). You own the OS up.
- **PaaS** — runtime platform (App Engine, Cloud Run, Elastic Beanstalk). You own the app; platform handles infra.
- **FaaS** — functions (Lambda, Cloud Functions). You own a handler; platform handles everything else.
- **SaaS** — finished product (Gmail, Slack). You own the data.

## Why it matters

Picking the right rung per workload is a major cost and velocity lever. Running a small API on a Kubernetes cluster is often absurd; Cloud Run would do it in ten lines of config.

## Key ideas

- Higher abstraction = less control, less portability, less ops
- Hybrid: different workloads on different rungs is normal
- Lock-in increases up the ladder — weigh deliberately

## Implementation in my projects

- [ ] Accel ERP — _Cloud Run (PaaS) + Cloud SQL (PaaS)._
- [ ] Pertamina Dashboard — _Cloud Functions (FaaS) + BigQuery (SaaS-ish)._
- [ ] rf-board — _Firebase (platform services)._
- [ ] Not yet implemented

## Related

- [Serverless trade-offs](./serverless-trade-offs.md)
- [Cloud-native principles](./cloud-native.md)

## References

- NIST SP 800-145 — Cloud computing definition
