# Unit testing

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Testing](./README.md)

Tests that exercise a single unit (class/function/module) in isolation — no I/O, no network, no time, no randomness. Fast feedback for correctness of the smallest pieces.

## What it is

Hundreds of millisecond-scale tests running on every save. Mocks/stubs for collaborators where necessary; fakes for infrastructure.

## Why it matters

The cheapest way to verify logic. Bugs caught here are 10–100× cheaper to fix than bugs caught in integration or E2E.

## Key ideas

- Test behavior, not implementation detail
- Arrange-Act-Assert keeps tests readable
- Brittle tests (over-mocked) are worse than missing tests
- Coverage is a lagging indicator — don't target a number

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Test doubles](./test-doubles.md)
- [TDD / BDD](./tdd-bdd.md)
- [Testability](../quality-attributes/testability.md)

## References

- Kent Beck, *Test Driven Development: By Example*
