# Environment parity

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Deployment & DevOps](./README.md)

Keep dev, staging, and production as similar as practical — same OS, same versions of the database, message broker, OS libraries. Gaps between environments are where bugs live.

## What it is

Twelve-Factor Factor X. Practically: containers everywhere, emulators when you can't run the real thing locally, seed data for dev that resembles prod shape.

## Why it matters

"Works in staging, breaks in prod" almost always traces back to a parity gap. Closing the gap reduces incidents more than almost any other single practice.

## Key ideas

- Use the same managed service in dev (or a close emulator) — not SQLite in dev, Postgres in prod
- Ephemeral PR environments for realistic testing
- Seed scripts for dev data; migrations under version control
- Time/timezone handling breaks across environments more than you'd expect

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase emulator suite for local development._
- [ ] Not yet implemented

## Related

- [12-factor app](../cloud/12-factor-app.md)
- [Configuration management](./configuration-management.md)

## References

- 12factor.net — Dev/prod parity
