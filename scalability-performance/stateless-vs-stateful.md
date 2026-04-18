# Stateless vs stateful services

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Scalability & Performance](./README.md)

Stateless: the service holds no per-request memory between calls; any instance can handle any request. Stateful: the service remembers (session, cache, in-memory data) across calls.

## What it is

Statelessness moves state to an external store (DB, cache, token). Stateful services either replicate state (hard) or route every user to the same instance (sticky sessions).

## Why it matters

Stateless scales horizontally without coordination. Stateful requires either session affinity (simple, fragile) or replication (complex).

## Key ideas

- Externalize session state — tokens, Redis, signed cookies
- "Sticky" routing is a band-aid with real costs
- Some workloads are inherently stateful (games, long-running workflows) — accept it and design accordingly

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Functions are stateless; Firestore holds state._
- [ ] Not yet implemented

## Related

- [Scaling strategies](./scaling-strategies.md)
- [Load balancing](./load-balancing.md)

## References

- Twelve-Factor App — factor VI: Processes
