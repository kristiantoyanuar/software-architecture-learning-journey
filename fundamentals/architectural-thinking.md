# Architectural thinking

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Fundamentals](./README.md)

The habit of evaluating decisions in terms of trade-offs, constraints, and long-horizon consequences — not "best" but "best given what we know now".

## What it is

A mindset. "It depends" as the starting point. Pairing any recommendation with its trade-offs. Knowing when to defer, when to commit.

## Why it matters

Pattern-matching from past projects breaks when the context changes. Thinking architecturally means reasoning about *this* system, not the last one.

## Key ideas

- Every decision has trade-offs
- Optimize for reversibility when uncertain
- Explicit quality-attribute priorities before technology choices
- Defer decisions until the cost of deciding is lower than the cost of delaying

## Trade-offs

| Upside | Downside |
| --- | --- |
| Better-calibrated decisions | Slower than "just pick Postgres" |

## Implementation in my projects

- [ ] **Accel ERP** — _A decision where I paused to think architecturally, and one where I didn't and paid for it._
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [Trade-off analysis](./trade-off-analysis.md)
- [Evolutionary architecture](./evolutionary-architecture.md)

## References

- *Fundamentals of Software Architecture* — Richards & Ford (2020), ch. 2
