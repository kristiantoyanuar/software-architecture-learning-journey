# Big ball of mud

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Anti-patterns](./README.md)

"A haphazardly structured, sprawling, sloppy, duct-tape-and-baling-wire, spaghetti-code jungle." (Foote & Yoder, 1997.) The default architecture of a long-running system without deliberate attention.

## What it is

No clear module boundaries, no enforced layers, everything reaches into everything. Adding a feature requires changes in a dozen places; nobody fully understands any of it.

## Why it matters

Arguably the most common architectural state in the world. The anti-pattern worth naming because it's what happens when you don't *have* an architecture.

## Key ideas

- Usually incremental — no one decision caused it
- Often economically rational (delivers features, kinda works)
- Strangler fig is the usual exit strategy

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Modular monolith](../architectural-styles/modular-monolith.md)
- [Strangler Fig](../patterns/strangler-fig.md)
- [Bounded Context](../domain-driven-design/bounded-context.md)

## References

- Foote & Yoder, "Big Ball of Mud" (1997, laputan.org/mud/)
