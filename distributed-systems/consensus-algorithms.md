# Consensus algorithms

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Distributed Systems](./README.md)

Protocols by which a set of unreliable nodes agree on a single value, even in the presence of failures. The building blocks of replicated state machines.

## What it is

- **Paxos** — Leslie Lamport (1989). Correct, famously hard to understand.
- **Raft** — Ongaro & Ousterhout (2014). Paxos's pedagogical cousin — designed for understandability; used by etcd, Consul, CockroachDB.
- **Byzantine variants** (PBFT, HotStuff) — tolerate malicious nodes; used in blockchains.

## Why it matters

Every distributed system that needs leader election, replicated config, or a consistent metadata store relies on a consensus protocol somewhere.

## Key ideas

- Majority quorum — `⌊N/2⌋ + 1` nodes must agree
- Liveness requires a stable leader eventually
- You rarely implement this — you use etcd / ZooKeeper / Spanner / a managed DB

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Leader election](./leader-election.md)
- [Distributed transactions](./distributed-transactions.md)

## References

- Ongaro & Ousterhout, "In Search of an Understandable Consensus Algorithm" (Raft, 2014)
- Lamport, "Paxos Made Simple" (2001)
