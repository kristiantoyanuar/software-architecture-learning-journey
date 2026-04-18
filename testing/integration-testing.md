# Integration testing

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Testing](./README.md)

Tests that exercise multiple components together — typically your code against a real database, message broker, or HTTP client — to catch the bugs that unit tests with mocks can't.

## What it is

Tests spin up real infrastructure (Testcontainers, ephemeral DBs, emulators) and run through representative flows. Slower than units, faster than E2E.

## Why it matters

Most production bugs live at integration points: SQL dialects, transaction boundaries, serialization, timezones, auth. Units with mocks can't see them.

## Key ideas

- Run against real dependencies where practical (Postgres in Docker > SQLite-in-memory)
- Keep test data minimal and per-test isolated
- Integration tests should be deterministic; flakiness is a bug in the test
- Parallelize aggressively — they're the long pole

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase emulator suite + Playwright._
- [ ] Not yet implemented

## Related

- [Test pyramid](./test-pyramid.md)
- [Contract testing](./contract-testing.md)

## References

- Testcontainers docs
