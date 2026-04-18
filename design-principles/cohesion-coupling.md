# Cohesion & coupling

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Design Principles](./README.md)

The two-axis grid by which modular designs are judged: **high cohesion** within a module, **low coupling** between modules.

## What it is

- **Cohesion** — how closely the things inside a module belong together
- **Coupling** — how much one module depends on the internals or behavior of another

## Why it matters

These two words compress most of what "good modularity" means. A change to a high-cohesion, low-coupling module ripples nowhere. The opposite is a big ball of mud.

## Key ideas

- Cohesion types (Yourdon & Constantine): functional > sequential > communicational > … > coincidental
- Coupling types: content > common > external > control > stamp > data (rough worst-to-best)
- Aim for *appropriate* coupling — not zero, but deliberate

## Trade-offs

| Upside | Downside |
| --- | --- |
| Change locality | Can lead to over-modularization |

## Implementation in my projects

- [ ] **Accel ERP** — _A highly cohesive module? A coupling I regret?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [SOLID](./solid.md)
- [Separation of concerns](./separation-of-concerns.md)
- [Information hiding](./information-hiding.md)
- [Bounded Context](../domain-driven-design/bounded-context.md)

## References

- Yourdon, Constantine, *Structured Design* (1979)
- *Fundamentals of Software Architecture* — Richards & Ford
