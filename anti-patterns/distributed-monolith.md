# Distributed monolith

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Anti-patterns](./README.md)

Microservices that must be deployed together to work. You paid the distribution tax (latency, failure, ops) without gaining the benefit (independent deploy, team autonomy).

## What it is

Symptoms: shared database across services, synchronous chains that fail if any node is down, schema changes that require coordinated releases, no service can be deployed alone.

## Why it matters

This is the most common failure mode of "let's do microservices." Worse than a monolith in every dimension, and harder to fix.

## Key ideas

- Shared DB is the smoking gun
- Sync-chains across many services multiply failure probability
- Root cause: services split along technical layers, not business capabilities (wrong Conway)
- Fix: consolidate back to a modular monolith, then re-split properly

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Microservices](../architectural-styles/microservices.md)
- [Modular monolith](../architectural-styles/modular-monolith.md)
- [Database per service](../data/database-per-service.md)
- [Bounded Context](../domain-driven-design/bounded-context.md)

## References

- Sam Newman, *Monolith to Microservices* (2019)
