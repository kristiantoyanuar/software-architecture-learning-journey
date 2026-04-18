# Law of Demeter

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Design Principles](./README.md)

"Only talk to your immediate friends." A method should only call methods on: its own object, its parameters, objects it creates, or its direct fields.

## What it is

A narrow form of loose coupling: avoid "train wrecks" like `a.getB().getC().doSomething()` that couple caller to three layers of structure.

## Why it matters

Reduces the surface area of change. If `b` restructures how it stores its `c`, the caller shouldn't care.

## Key ideas

- "Tell, don't ask" — delegate operations instead of pulling state out
- Dotted chains on data-transfer objects are fine (they have no behavior to hide)
- DSLs and fluent interfaces deliberately violate it

## Trade-offs

| Upside | Downside |
| --- | --- |
| Lower structural coupling | Can require lots of pass-through methods |

## Implementation in my projects

- [ ] **Accel ERP** — _Service-layer examples?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [Cohesion & coupling](./cohesion-coupling.md)
- [Information hiding](./information-hiding.md)

## References

- Lieberherr & Holland, "Assuring good style for object-oriented programs" (1989)
