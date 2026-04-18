# Test doubles (mocks, stubs, fakes, spies, dummies)

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Testing](./README.md)

Substitutes for real collaborators in a test. The terms get used loosely; Fowler's taxonomy pins them down.

## What it is

- **Dummy** — passed around, never used
- **Stub** — returns canned responses
- **Fake** — working implementation, simplified (in-memory DB)
- **Spy** — records interactions for assertion
- **Mock** — pre-programmed with expectations, verifies them

## Why it matters

Over-mocked tests pass even when the real code is broken. Under-using doubles makes tests slow. Picking the right double per situation is the skill.

## Key ideas

- Prefer fakes when available — real behavior with fewer strings attached
- Mock only at system boundaries (network, DB, time, randomness)
- "Don't mock what you don't own" — wrap first, then mock the wrapper

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Unit testing](./unit-testing.md)
- [Testability](../quality-attributes/testability.md)

## References

- Martin Fowler, "Mocks Aren't Stubs"
