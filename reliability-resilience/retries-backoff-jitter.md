# Retries, backoff, jitter (deep dive)

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Reliability & Resilience](./README.md)

The standard combination for surviving transient failures without amplifying them: retry on failure, delay exponentially between attempts, randomize the delay to decorrelate clients.

## What it is

See also [retry-with-backoff pattern](../patterns/retry-with-backoff.md). Extended treatment: retry budgets, retry storms, adaptive algorithms, server hints (`Retry-After`).

## Why it matters

Naive retries cause outages — retry storms can knock a recovering dependency back over. Backoff + jitter + bounded attempts is non-negotiable at scale.

## Key ideas

- **Full jitter** (`random(0, base * 2^n)`) is the current recommended form
- Retry budgets at the client: cap total retry attempts per unit time
- Exponential growth capped at a ceiling
- Retries only for idempotent or dedup-keyed operations

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Retry with backoff (pattern)](../patterns/retry-with-backoff.md)
- [Circuit breaker](../patterns/circuit-breaker.md)
- [Idempotency](../distributed-systems/idempotency.md)

## References

- AWS Architecture Blog — "Exponential Backoff and Jitter"
- Google SRE Book ch. 22
