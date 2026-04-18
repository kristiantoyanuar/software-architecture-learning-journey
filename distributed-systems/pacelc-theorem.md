# PACELC theorem

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Distributed Systems](./README.md)

If there is a partition (P), trade Availability (A) vs Consistency (C); Else (E), trade Latency (L) vs Consistency (C).

## What it is

Daniel Abadi, 2010. Extends CAP to describe behavior in the *absence* of partitions — which is where most systems operate most of the time.

## Why it matters

CAP alone doesn't distinguish systems that behave identically during partitions but very differently during normal operation. PACELC captures that.

## Key ideas

- Systems are typically classified as PA/EL or PC/EC
- DynamoDB: PA/EL — optimize availability and latency
- Traditional RDBMS: PC/EC — optimize consistency always
- Many "NewSQL" systems aim for PC/EC with paxos/raft

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [CAP theorem](./cap-theorem.md)
- [Consistency models](./consistency-models.md)

## References

- Daniel Abadi, "Consistency Tradeoffs in Modern Distributed Database System Design" (2012)
