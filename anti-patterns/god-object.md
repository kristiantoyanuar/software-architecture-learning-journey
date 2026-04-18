# God object

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Anti-patterns](./README.md)

A single class (or module, or service) that does too much — holds too much state, coordinates too many things, knows about too much of the system.

## What it is

The hallmark: a class with thousands of lines, dozens of methods, and every team's feature somewhere inside. Touching it requires understanding everything. Also called "the blob."

## Why it matters

God objects are the endpoint of unchecked feature growth without refactoring. They fail SRP, make testing hard, and cause merge conflicts across teams.

## Key ideas

- Often starts as a `UserService` or `OrderManager` — innocuous name
- Symptoms: fear of refactoring, frequent merge conflicts, most tests need it
- Break it down by concern: per-subdomain modules

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [SOLID → SRP](../design-principles/solid.md)
- [Cohesion & coupling](../design-principles/cohesion-coupling.md)
- [Separation of concerns](../design-principles/separation-of-concerns.md)

## References

- William Brown et al., *AntiPatterns* (1998)
