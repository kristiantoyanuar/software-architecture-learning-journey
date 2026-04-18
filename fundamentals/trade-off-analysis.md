# Trade-off analysis

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Fundamentals](./README.md)

A structured comparison of architectural options against the quality attributes and constraints that matter for the system.

## What it is

Options on one axis, criteria on the other, honest scoring in the cells. ATAM (Architecture Tradeoff Analysis Method) is the heavyweight version; a scored decision matrix is the lightweight one.

## Why it matters

Most bad architecture decisions are not bad *choices* — they're unconsidered choices. Writing down the alternatives and criteria forces you to name what you're optimizing for.

## Key ideas

- Name the quality attributes first (performance, scalability, cost, time-to-learn, …)
- Weight them — they're never equal
- Score each option; be honest when two options tie
- Record the winner *and the runners-up* in an ADR

## Trade-offs

| Upside | Downside |
| --- | --- |
| Surface hidden priorities | Pseudo-quantification ("4 vs 5") can mislead |

## Implementation in my projects

- [ ] **Accel ERP** — _A decision where I wrote down the trade-offs explicitly vs one where I didn't._
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Example

| Criterion (weight) | Option A: Monolith | Option B: Microservices |
| --- | --- | --- |
| Time to first deploy (0.3) | 5 | 2 |
| Independent scaling (0.2) | 2 | 5 |
| Team autonomy (0.2) | 2 | 5 |
| Operational cost (0.3) | 4 | 2 |
| **Weighted total** | **3.5** | **3.3** |

## Related

- [Architectural thinking](./architectural-thinking.md)
- [Architectural Decision Records](./architectural-decision-records.md)
- [Quality Attributes](../quality-attributes/)

## References

- *Fundamentals of Software Architecture* — Richards & Ford (2020), ch. 19
- ATAM — Clements, Kazman, Klein (2002)
