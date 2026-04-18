# Testability

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Quality Attributes](./README.md)

The degree to which the system supports writing effective, reliable, fast automated tests at appropriate levels.

## What it is

Testability is largely a structural property: high-coupling code is hard to isolate; hidden dependencies are hard to fake; side effects in constructors are hard to unit-test.

## Why it matters

Untestable code is effectively unchangeable at scale. Testability and maintainability move together.

## Key ideas

- Dependency injection as a testability lever
- Seams at I/O boundaries
- Deterministic tests only (no time, randomness, or network in unit tests)
- Fast feedback loop as a non-functional requirement

## Trade-offs

| Upside | Downside |
| --- | --- |
| Confident refactoring | Test infrastructure cost |

## Implementation in my projects

- [ ] **Accel ERP** — _Which layers are well-tested? Which aren't?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _Playwright + emulator suite._
- [ ] Not yet implemented

## Related

- [Testing](../testing/)
- [Dependency Injection](../patterns/dependency-injection.md)
- [Maintainability](./maintainability.md)

## References

- *Working Effectively with Legacy Code* — Michael Feathers
