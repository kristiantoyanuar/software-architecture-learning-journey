# CAP theorem

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Distributed Systems](./README.md)

In a distributed system, during a network partition you must choose between **Consistency** (every read sees the latest write) and **Availability** (every request gets a non-error response). You cannot have both.

## What it is

Eric Brewer, 2000. The "P" is a given — network partitions happen. The choice is what to do when one occurs: refuse writes (CP) or accept them at the cost of consistency (AP).

## Why it matters

CAP is often mis-stated as "pick two of three." The useful framing: your system is CP or AP *during a partition*, and normally behaves like it wants to be both.

## Key ideas

- The choice is per-operation, not per-system — one endpoint can be CP, another AP
- Many "CA" databases are really CP systems that assume partitions won't happen
- PACELC extends this for the non-partitioned case

## Implementation in my projects

- [ ] Accel ERP — _Which operations favor consistency, which favor availability?_
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firestore is effectively CP with strong consistency; availability via SLA._
- [ ] Not yet implemented

## Related

- [PACELC theorem](./pacelc-theorem.md)
- [Consistency models](./consistency-models.md)
- [Availability](../quality-attributes/availability.md)

## References

- Gilbert & Lynch formal proof (2002)
- Brewer, "CAP twelve years later" (2012)
