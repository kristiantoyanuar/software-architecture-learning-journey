# Graceful degradation

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Reliability & Resilience](./README.md)

When a dependency fails, the system keeps providing reduced but useful service rather than failing outright.

## What it is

Examples: recommendations down → show a default list; payments flaky → queue orders for async processing; search slow → return cached results with a staleness notice.

## Why it matters

Users forgive degraded service. They remember "the whole thing was broken." Graceful degradation is the difference.

## Key ideas

- Identify non-critical features first — they're the first to shed
- Fallbacks must be pre-wired, not invented at 2am
- Clearly surface degraded state to the user when appropriate

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Circuit breaker](../patterns/circuit-breaker.md)
- [Fault tolerance](./fault-tolerance.md)

## References

- *Release It!* — Nygard
