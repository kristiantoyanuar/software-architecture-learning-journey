# Consistency models

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Distributed Systems](./README.md)

The spectrum of guarantees a distributed store gives about what reads can observe after writes — from strict linearizability to lazy eventual consistency.

## What it is

Rough hierarchy, strong to weak:
- **Strict / linearizable** — every op appears atomic, globally ordered
- **Sequential** — ops appear in *some* total order consistent with each client
- **Causal** — causally related ops observed in order; unrelated ops may reorder
- **Read-your-writes** / **monotonic reads** — client-centric guarantees
- **Eventual** — convergence given enough quiet time

## Why it matters

Choosing the right model per operation is the core skill of distributed data design. "Strong consistency" costs latency; "eventual" costs reasoning.

## Key ideas

- Different operations in the same system can use different models
- Weaker models scale; stronger models are easier to reason about
- CRDTs make eventual consistency practically tolerable for specific data shapes

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firestore offers strong consistency for single-doc reads._
- [ ] Not yet implemented

## Related

- [CAP theorem](./cap-theorem.md)
- [Eventual consistency](./eventual-consistency.md)
- [Clocks and ordering](./clocks-and-ordering.md)

## References

- *Designing Data-Intensive Applications* — Kleppmann, ch. 9
- Jepsen documentation on consistency models
