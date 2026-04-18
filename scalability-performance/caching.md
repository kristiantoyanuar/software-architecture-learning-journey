# Caching

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Scalability & Performance](./README.md)

Store the result of an expensive computation close to the caller and reuse it while it's still valid. Universal performance lever — and universal correctness trap.

## What it is

Layers, from fastest to slowest: CPU → L1/L2 → process memory → local disk → in-cluster cache (Redis) → CDN → DB. Architectural caching usually lives from process memory outward.

## Why it matters

A well-placed cache is often worth 10–100× speedup on a hot path. A poorly-placed one serves stale data and introduces races.

## Key ideas

- TTL + proactive invalidation — hybrids beat either alone
- Cache the right *shape* of data, not just the raw record
- Observability (hit rate, miss reason) is essential
- Stampede protection: request coalescing, probabilistic early refresh

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Caching strategies (data-layer)](../data/caching-strategies.md)
- [CDN](./cdn.md)
- [Materialized views](../data/materialized-views.md)

## References

- "There are only two hard things in Computer Science…" — Phil Karlton
