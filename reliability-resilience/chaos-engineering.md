# Chaos engineering

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Reliability & Resilience](./README.md)

Deliberately inject failures into a running system to discover how it actually behaves under stress — before reality does it for you.

## What it is

Netflix Chaos Monkey was the original. Modern practice: controlled experiments with hypotheses, blast-radius limits, run in production when mature. Tools: Gremlin, LitmusChaos, Chaos Toolkit.

## Why it matters

You cannot reason your way to production reliability. Every assumption ("retries will save us", "failover is automatic") needs empirical validation.

## Key ideas

- Start small — non-prod, one component — before going wide
- Hypothesis, blast radius, abort criteria, observables
- Run during business hours, with humans watching
- Game days are the low-tech version; valuable on day one

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Fault tolerance](./fault-tolerance.md)
- [Disaster recovery](./disaster-recovery.md)

## References

- Rosenthal et al., *Chaos Engineering* (2020)
- principlesofchaos.org
