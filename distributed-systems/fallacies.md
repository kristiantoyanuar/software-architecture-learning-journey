# Fallacies of distributed computing

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Distributed Systems](./README.md)

Eight false assumptions that distributed-systems beginners make (Peter Deutsch + James Gosling, 1990s):

1. The network is reliable.
2. Latency is zero.
3. Bandwidth is infinite.
4. The network is secure.
5. Topology doesn't change.
6. There is one administrator.
7. Transport cost is zero.
8. The network is homogeneous.

## What it is

A checklist of quiet assumptions baked into naive code that will eventually fail in production.

## Why it matters

Most bugs in distributed systems come from pretending one of these isn't a fallacy. Every one of these assumptions is false, often at the worst possible time.

## Key ideas

- Plan for failure at every network boundary
- Budget for latency; measure, don't guess
- Idempotency and retries are non-optional
- Network security ≠ trusted, even inside a VPC

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Retry with backoff](../patterns/retry-with-backoff.md)
- [Circuit breaker](../patterns/circuit-breaker.md)
- [Idempotency](./idempotency.md)

## References

- Waldo, Wyant, Wollrath, Kendall — "A Note on Distributed Computing" (1994)
