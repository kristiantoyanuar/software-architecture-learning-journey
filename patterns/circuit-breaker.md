# Circuit breaker

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Patterns](./README.md)

Wrap a remote call in a state machine (closed → open → half-open) that short-circuits calls after failure thresholds, protecting both the caller and the failing dependency.

## What it is

Nygard's *Release It!*. States:
- **Closed** — calls flow through; failures counted
- **Open** — calls fail fast without touching the dependency
- **Half-open** — a trickle of calls tested; success closes, failure re-opens

## Why it matters

Cascading failures happen when a slow dependency holds threads open across the caller. Circuit breakers fail fast, preserving the caller's capacity for work it *can* do.

## Key ideas

- Timeouts are a prerequisite — without them the breaker never trips
- Metrics + alerts on open-state transitions (you want to know)
- Per-dependency breakers, not one global one

## Implementation in my projects

- [ ] Accel ERP — _Resilience4j? Hystrix (deprecated)?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Bulkhead](./bulkhead.md)
- [Retry with backoff](./retry-with-backoff.md)
- [Timeouts](../reliability-resilience/timeouts.md)

## References

- Nygard, *Release It!* (2nd ed., 2018)
- Resilience4j / Polly docs
