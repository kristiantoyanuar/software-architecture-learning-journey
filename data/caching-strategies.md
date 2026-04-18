# Caching strategies

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Data](./README.md)

Patterns for keeping frequently-read data close to the caller — and for keeping it correct.

## What it is

- **Cache-aside (lazy)** — app reads cache, on miss reads DB and populates
- **Read-through** — cache sits in front; app only talks to cache
- **Write-through** — writes go to cache and DB atomically
- **Write-behind** — writes go to cache first, DB async
- **Refresh-ahead** — proactively refresh before TTL expiry

## Why it matters

"There are only two hard problems in computer science: cache invalidation and naming things." Get the invalidation strategy wrong and you serve stale data or stampede the DB.

## Key ideas

- TTL is the most common invalidation; event-driven invalidation for hot data
- Cache stampede: use request coalescing or probabilistic early expiry
- Cache only the expensive-to-compute, frequently-read slices

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Caching (in scalability)](../scalability-performance/caching.md)
- [CDN](../scalability-performance/cdn.md)
- [Materialized views](./materialized-views.md)

## References

- AWS caching best-practices guide
