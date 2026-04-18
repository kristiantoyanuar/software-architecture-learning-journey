# Strangler Fig

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Patterns](./README.md)

Incrementally replace a legacy system by routing more and more functionality to a new system over time — named after the fig tree that grows around its host and eventually replaces it.

## What it is

Fowler, 2004. The alternative to a big-bang rewrite. You put a facade (often an HTTP proxy or router) in front of the legacy system, then migrate endpoints one by one.

## Why it matters

Rewrites fail. The strangler fig is the only incrementally-shippable migration strategy that keeps the lights on throughout.

## Key ideas

- Facade at the seam lets you migrate endpoint-by-endpoint
- Write-path migration is harder than read-path (dual-write, CDC)
- Have a visible, time-boxed deletion plan or legacy lives forever

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Anti-corruption layer](./anti-corruption-layer.md)
- [API gateway](../integration/api-gateway.md)
- [Change Data Capture](../data/change-data-capture.md)

## References

- Fowler, "StranglerFigApplication" — martinfowler.com/bliki/StranglerFigApplication.html
- Sam Newman, *Monolith to Microservices* (2019)
