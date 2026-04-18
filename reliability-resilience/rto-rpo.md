# RTO / RPO

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Reliability & Resilience](./README.md)

- **RTO** — Recovery Time Objective. How long can we be down?
- **RPO** — Recovery Point Objective. How much data can we afford to lose?

## What it is

The two numbers that drive every DR architecture decision. Lower numbers cost exponentially more: near-zero RTO requires hot standby; near-zero RPO requires synchronous replication.

## Why it matters

Picking the right RTO/RPO — per system — is the prerequisite to any investment in replication, backup, or failover infrastructure.

## Key ideas

- Different systems deserve different RTO/RPO — not everything needs hot DR
- Measure what you can deliver; gap between target and actual is the roadmap
- DR tier classification: tier 0 (mission-critical) to tier 3 (nice-to-have)

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Disaster recovery](./disaster-recovery.md)
- [Availability](../quality-attributes/availability.md)

## References

- NIST SP 800-34 — Contingency Planning Guide
