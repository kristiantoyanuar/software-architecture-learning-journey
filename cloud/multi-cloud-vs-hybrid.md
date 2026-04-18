# Multi-cloud vs hybrid

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Cloud](./README.md)

- **Multi-cloud** — running across multiple public cloud vendors (AWS + GCP + Azure).
- **Hybrid** — running across public cloud(s) plus on-prem.

## What it is

Both are often sold as architectural goods in themselves. Usually they're costs absorbed for a specific reason — compliance, acquisition, lock-in fear, existing investment.

## Why it matters

Multi-cloud taken as a default constrains you to the lowest common denominator of services — which is VMs and object storage. That gives up the main reason you're on cloud: managed services.

## Key ideas

- "Portable" workloads usually cost more than single-cloud ones
- Disaster-recovery multi-cloud is different from active-active multi-cloud
- Data gravity is the real lock-in — moving bytes is slow and expensive
- Hybrid often for compliance or latency; multi-cloud often for leverage

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Vendor lock-in](../anti-patterns/vendor-lock-in.md)
- [Service models](./service-models.md)

## References

- Gregor Hohpe — "multi-cloud is not a goal" talks
