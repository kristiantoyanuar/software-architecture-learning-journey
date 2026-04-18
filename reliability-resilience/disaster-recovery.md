# Disaster recovery

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Reliability & Resilience](./README.md)

The plan, infrastructure, and practice for restoring service after a large-scale failure — region loss, data corruption, accidental deletion, ransomware.

## What it is

Backups + runbooks + tested restoration. "We have backups" is not a DR plan; "we have restored from backups to a working system within X hours, and we practiced it last quarter" is.

## Why it matters

Most outages are recoverable. The long-tail catastrophic ones — without a DR plan and drilled response — are the ones that end companies.

## Key ideas

- Backups are worthless until you've restored from them
- 3-2-1 rule: 3 copies, 2 media, 1 off-site/off-account
- DR for data is different from DR for compute (RPO vs RTO)
- Immutable backups against ransomware

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [RTO / RPO](./rto-rpo.md)
- [Replication](../data/replication.md)

## References

- AWS / GCP DR whitepapers
