# Monolithic architecture

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Architectural Styles](./README.md)

A single deployable unit containing all of the application's functionality. The default and, for many systems, the right answer.

## What it is

One process, one repo, one deploy. All code runs in the same memory space; all modules share the same runtime and (typically) the same database.

## Why it matters

Microservices hype overshadows that most teams ship *and maintain* faster on a monolith. Distribution is a tax — don't pay it without a reason.

## Key ideas

- Simple deploys, easy refactoring across module boundaries
- Scales vertically; horizontally if stateless
- Breaks down at very large team sizes or very uneven scaling profiles
- "Monolith" is not an insult — "big ball of mud" is

## Trade-offs

| Upside | Downside |
| --- | --- |
| Simplicity, fast iteration | Shared failure domain, coarse scaling |

## Implementation in my projects

- [ ] Accel ERP — _Modular monolith? Or trending toward distributed?_
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase Functions is the "services" side; web is a monolith._
- [ ] Not yet implemented

## Related

- [Modular monolith](./modular-monolith.md)
- [Microservices](./microservices.md)
- [Big ball of mud](../anti-patterns/big-ball-of-mud.md)

## References

- Sam Newman, *Monolith to Microservices* (2019)
