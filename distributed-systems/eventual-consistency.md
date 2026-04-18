# Eventual consistency

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Distributed Systems](./README.md)

A consistency guarantee that, if no new writes occur, all replicas eventually converge to the same value. Strong on scalability; weak on reasoning.

## What it is

You can read stale data. Different replicas can disagree. Given enough quiet time, they don't. That's the whole promise.

## Why it matters

Most globally-distributed systems are eventually consistent under the hood. Handling the inconsistency window — both in code and in UX — is where the real cost lives.

## Key ideas

- Read-your-writes is a useful client-side reinforcement
- Conflict resolution: last-write-wins, vector-clock merges, CRDTs
- UX patterns: optimistic updates with reconciliation on error

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firestore strong-consistent single-doc reads; collection queries can lag._
- [ ] Not yet implemented

## Related

- [Consistency models](./consistency-models.md)
- [CAP theorem](./cap-theorem.md)

## References

- Werner Vogels, "Eventually Consistent" (CACM, 2009)
