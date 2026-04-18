# Strategic vs. tactical DDD

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Domain-Driven Design](./README.md)

Strategic DDD draws the boundaries. Tactical DDD fills them in.

## What it is

- **Strategic** — sub-domains (core, supporting, generic), bounded contexts, context mapping, strategic classification
- **Tactical** — entities, value objects, aggregates, domain services, repositories, factories, events

## Why it matters

Tactical patterns without strategic context become bureaucratic. Strategic without tactical stays on the whiteboard. Both are needed, in that order.

## Key ideas

- Strategic first — get boundaries right before implementation patterns
- Core domain deserves the richest modeling; generic sub-domains can be off-the-shelf
- Tactical patterns are tools, not mandatory structure

## Implementation in my projects

- [ ] Accel ERP — _Have we identified core vs. supporting sub-domains?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Bounded Context](./bounded-context.md)
- [Context mapping](./context-mapping.md)
- [Aggregate](./aggregate.md)

## References

- Vlad Khononov, *Learning Domain-Driven Design* (2021)
