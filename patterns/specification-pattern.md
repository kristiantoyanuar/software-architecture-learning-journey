# Specification pattern

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Patterns](./README.md)

Encapsulate a business rule ("is this customer eligible?", "does this invoice match the filter?") as a reusable, composable object.

## What it is

A predicate-as-object. Supports `and`, `or`, `not` composition. Often used alongside repositories to build query predicates without leaking ORM details.

## Why it matters

Business rules scatter into ad-hoc `if` chains over time. Specifications centralize them, make them reusable for querying *and* in-memory validation, and testable in isolation.

## Key ideas

- One specification per business rule
- Composable algebraically
- Can translate to SQL/Criteria (query spec) or stay in-memory (domain spec)

## Implementation in my projects

- [ ] Accel ERP — _Spring Data Specifications?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Repository pattern](./repository-pattern.md)

## References

- Evans & Fowler, "Specifications" (2003)
