# Property-based testing

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Testing](./README.md)

Instead of example-based tests ("sort([3,1,2]) == [1,2,3]"), assert *properties* that must hold for many inputs, and let a generator try many random cases: "for any list, sort(sort(l)) == sort(l)."

## What it is

QuickCheck (Haskell), Hypothesis (Python), fast-check (JS), jqwik (Java). Failures are automatically shrunk to minimal reproducing inputs.

## Why it matters

Finds edge cases humans don't think to try. Especially powerful for parsers, serializers, invariants, algebraic operations.

## Key ideas

- Generators for your domain types
- Shrinking is what makes the failures actionable
- Model-based tests: generate sequences of operations, assert invariants
- Not a replacement for example tests — a complement

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [TDD / BDD](./tdd-bdd.md)

## References

- Hypothesis / fast-check / jqwik docs
- John Hughes, "QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs" (2000)
