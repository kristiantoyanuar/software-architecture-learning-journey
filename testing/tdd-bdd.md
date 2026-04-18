# TDD / BDD

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Testing](./README.md)

- **TDD** — Test-Driven Development. Write a failing test, write the code to make it pass, refactor. Repeat.
- **BDD** — Behavior-Driven Development. Same discipline, framed in business-readable scenarios (Given/When/Then).

## What it is

TDD is a design technique that happens to produce tests. BDD uses the test as a conversation artifact with non-engineers. Both are about designing via concrete examples.

## Why it matters

TDD tends to produce small, testable units with low coupling — the same properties good design wants. The tests are a byproduct, not the product.

## Key ideas

- Red-green-refactor is the cycle
- "TDD didn't work for me" usually means "I wrote tests after the code, which isn't TDD"
- BDD scenarios are a stakeholder conversation tool; the Cucumber syntax is optional

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Unit testing](./unit-testing.md)
- [Testability](../quality-attributes/testability.md)

## References

- Kent Beck, *Test Driven Development: By Example*
- Dan North, "Introducing BDD" (2006)
