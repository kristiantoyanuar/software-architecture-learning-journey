# Retry with backoff (and jitter)

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Patterns](./README.md)

When a remote call fails transiently, retry — but with exponentially increasing delays and random jitter, to avoid hammering the failing dependency and synchronizing retries across clients.

## What it is

`delay = min(cap, base * 2^attempt) * random(0..1)` is the common form ("full jitter"). Combine with a retry cap and a circuit breaker for back-off beyond the transient window.

## Why it matters

Naive retry loops turn a brief dependency blip into a self-sustaining outage ("thundering herd"). Backoff + jitter decorrelates clients and lets the downstream recover.

## Key ideas

- Only retry idempotent or explicitly retry-safe operations
- Respect `Retry-After` headers and per-downstream budgets
- Pair with circuit breaker for the non-transient case

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Circuit breaker](./circuit-breaker.md)
- [Idempotent consumer](./idempotent-consumer.md)
- [Retries, backoff, jitter (deep dive)](../reliability-resilience/retries-backoff-jitter.md)

## References

- AWS Architecture Blog — "Exponential Backoff and Jitter"
