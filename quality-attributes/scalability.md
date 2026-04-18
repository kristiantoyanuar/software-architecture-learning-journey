# Scalability

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Quality Attributes](./README.md)

The ability to handle increased load by adding resources — ideally without redesign.

## What it is

Often conflated with performance, but distinct: a fast single-server system can scale terribly. Scalability is about how performance degrades (or doesn't) as load grows.

## Why it matters

Growth is usually non-linear. An architecture that fits today's load but not 10× has a rewrite in its future.

## Key ideas

- Vertical (scale up) vs horizontal (scale out)
- Stateless services scale easiest
- The bottleneck is almost always the database
- Load patterns: steady, bursty, diurnal, viral

## Trade-offs

| Upside | Downside |
| --- | --- |
| Headroom for growth | Complexity, cost |

## Implementation in my projects

- [ ] **Accel ERP** — _Scale model: how many tenants? Growth pattern?_
- [ ] **Pertamina Dashboard** — _Data volume scaling via BigQuery._
- [ ] **rf-board** — _Firestore auto-scales but pricing is per read._
- [ ] Not yet implemented

## Related

- [Scaling strategies](../scalability-performance/scaling-strategies.md)
- [Stateless vs stateful](../scalability-performance/stateless-vs-stateful.md)
- [Sharding](../data/sharding.md)

## References

- *Designing Data-Intensive Applications* — Kleppmann
- *The Art of Scalability* — Abbott & Fisher
