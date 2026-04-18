# DDD overview

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Domain-Driven Design](./README.md)

A design approach for complex business domains: model the domain explicitly, use the domain experts' language in the code, and draw hard boundaries around each sub-domain.

## What it is

Eric Evans, 2003. Two halves:
- **Strategic DDD** — bounded contexts, context mapping, sub-domains
- **Tactical DDD** — entities, value objects, aggregates, domain events, repositories

## Why it matters

For complex domains, the cost of misalignment between code and business concepts dominates everything else. DDD makes alignment a primary design goal.

## Key ideas

- Talk to domain experts; listen for the words they use
- Model the *problem* before modeling the solution
- DDD is overkill for CRUD apps with no domain complexity

## Implementation in my projects

- [ ] Accel ERP — _Domain is naturally complex — DDD applies. How much do we use?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Strategic vs. tactical DDD](./strategic-vs-tactical.md)
- [Bounded Context](./bounded-context.md)
- [Ubiquitous language](./ubiquitous-language.md)

## References

- Eric Evans, *Domain-Driven Design* (2003)
- Vlad Khononov, *Learning Domain-Driven Design* (2021)
