# Timeouts

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Reliability & Resilience](./README.md)

Every remote call must have a timeout. Without one, a single slow dependency can exhaust the caller's threads, connections, and patience.

## What it is

Timeouts at every layer: connect, read, write, total. Budget propagation: if the caller has 300ms left, don't spend 500ms downstream.

## Why it matters

Missing timeouts are the most common cause of cascading failure. A slow dependency shouldn't stop other work.

## Key ideas

- Default timeouts in most clients are either too long or infinite — override them
- Context deadlines / per-request budgets, not global configs
- Timeouts must be shorter than the caller's SLO
- Timeout + retry needs to stay within the original budget

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Circuit breaker](../patterns/circuit-breaker.md)
- [Retries, backoff, jitter](./retries-backoff-jitter.md)

## References

- *Release It!* — Nygard
