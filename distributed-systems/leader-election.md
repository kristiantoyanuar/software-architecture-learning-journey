# Leader election

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Distributed Systems](./README.md)

When a workload needs exactly one node to act (scheduled jobs, cluster coordinator, primary replica), leader election picks one and fails over if that node dies.

## What it is

Typically built on top of a consensus store (ZooKeeper, etcd) via a lease or ephemeral lock. The winner holds the lease; loss of the lease means loss of leadership.

## Why it matters

Race conditions from "accidentally running a cron job twice" are common and often silent. A proper leader-election primitive eliminates the category.

## Key ideas

- Leases with renewal, not locks held forever
- Fencing tokens (monotonic ID) to guard against zombie leaders
- Don't roll your own — use the consensus store you already have

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Cloud Scheduler + Functions — implicit single-leader from the platform._
- [ ] Not yet implemented

## Related

- [Consensus algorithms](./consensus-algorithms.md)
- [Service discovery](./service-discovery.md)

## References

- Google Chubby paper (2006)
- etcd leader-election recipes
