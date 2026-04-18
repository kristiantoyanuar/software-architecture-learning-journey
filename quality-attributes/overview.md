# Quality attributes — overview

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Quality Attributes](./README.md)

The measurable, architecturally-significant properties of a system beyond its features — performance, scalability, security, maintainability, and so on.

## What it is

Every architecture prioritizes some attributes over others. Clarifying which ones, and to what degree, is the real job before any technology selection.

## Why it matters

Features answer *what* the system does. Quality attributes answer *how well*. Most architectural disasters are quality-attribute failures under load, under attack, or under change.

## Key ideas

- Attributes interact: maximize one and you'll trade off another
- Specify targets (p99 < 200ms), not adjectives ("fast")
- Only a handful can be top priority; name them

## Trade-offs

Classic tensions:

- Performance ↔ Maintainability
- Availability ↔ Consistency (CAP)
- Security ↔ Usability
- Flexibility ↔ Simplicity

## Implementation in my projects

- [ ] **Accel ERP** — _Top 3 QAs?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [Fundamentals → Trade-off analysis](../fundamentals/trade-off-analysis.md)
- [CAP Theorem](../distributed-systems/cap-theorem.md)

## References

- *Software Architecture in Practice* — Bass, Clements, Kazman
- ISO/IEC 25010 (product quality model)
