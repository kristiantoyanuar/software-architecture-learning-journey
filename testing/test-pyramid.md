# Test pyramid

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Testing](./README.md)

Cohn's mental model: many fast unit tests at the base, fewer integration tests in the middle, a thin layer of end-to-end tests at the top. Speed and coverage trade off with realism.

## What it is

Alternatives and refinements: Kent C. Dodds' Testing Trophy (more integration, fewer units), the Honeycomb (integration-heavy for microservices). All respond to the same concern: unit tests alone don't catch enough.

## Why it matters

Rebalancing the pyramid per system matters. A test suite heavy on E2E is slow and flaky; one with only units misses everything that crosses a boundary.

## Key ideas

- Fast feedback at the base is non-negotiable
- Each level tests what the one below can't
- Ice-cream-cone anti-pattern: heavy E2E, thin unit — avoid

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Playwright E2E + emulator integration; light on units._
- [ ] Not yet implemented

## Related

- [Unit testing](./unit-testing.md)
- [Integration testing](./integration-testing.md)
- [E2E testing](./e2e-testing.md)

## References

- Mike Cohn, *Succeeding with Agile* (2009)
- Kent C. Dodds, "The Testing Trophy"
