# Vendor lock-in

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Anti-patterns](./README.md)

Dependency on a specific vendor's APIs, data formats, or proprietary services such that switching would require significant rework. Not always bad — worth naming so you can choose it deliberately.

## What it is

Cloud-specific services (Dynamo, BigQuery, Cloud Functions), proprietary protocols, managed databases with vendor-specific SQL dialects, SaaS integrations with proprietary data models.

## Why it matters

Lock-in has real switching cost. Sometimes that cost is worth the productivity gain; sometimes it's a gun pointed at the business when pricing changes or the service is deprecated.

## Key ideas

- Different axes of lock-in: API lock-in, data lock-in, skill lock-in, operational lock-in
- Data lock-in is the heaviest — the bytes are the hardest thing to move
- "Portability" often costs more than paying the lock-in — measure before optimizing
- Abstract cautiously — premature abstractions create their own lock-in to a bad interface

## Implementation in my projects

- [ ] Accel ERP — _GCP services — how deep does lock-in go?_
- [ ] Pertamina Dashboard — _BigQuery dependency is significant._
- [ ] rf-board — _Firebase lock-in is high; acceptable trade-off given scale._
- [ ] Not yet implemented

## Related

- [Multi-cloud vs hybrid](../cloud/multi-cloud-vs-hybrid.md)
- [Service models](../cloud/service-models.md)

## References

- Gregor Hohpe — blog posts on lock-in economics
