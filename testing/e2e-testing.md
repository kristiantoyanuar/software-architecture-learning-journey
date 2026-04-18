# End-to-end (E2E) testing

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Testing](./README.md)

Tests that drive the whole system from the outside — browser automation clicking through real UI, hitting real APIs, real DB. Highest realism, highest cost.

## What it is

Playwright, Cypress, Selenium for web. XCUITest / Espresso for mobile. Usually run on each PR against a staging-like environment.

## Why it matters

Only E2E catches the bugs that emerge from the full stack together — auth flows, routing, CDN behaviors, real browser quirks.

## Key ideas

- Keep the E2E layer thin — it's the slowest and flakiest
- Focus on critical user journeys, not every edge case
- Isolate test data; use fixtures; reset state between runs
- Flakiness-handling: retries, proper waits, no `sleep`

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Playwright with Firebase emulator; dual-auth test pattern._
- [ ] Not yet implemented

## Related

- [Test pyramid](./test-pyramid.md)
- [Integration testing](./integration-testing.md)

## References

- Playwright / Cypress docs
