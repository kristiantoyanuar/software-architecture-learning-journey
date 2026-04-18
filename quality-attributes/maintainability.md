# Maintainability

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Quality Attributes](./README.md)

How easily the system can be understood, modified, and extended — by someone who didn't write it, six months from now.

## What it is

An emergent property of code clarity, module boundaries, documentation, test coverage, and tooling. The attribute that compounds the most over time.

## Why it matters

Most software-engineering time is spent reading, not writing. Maintainability is the only attribute whose cost of neglect is paid by every subsequent change.

## Key ideas

- Low cognitive load per module
- Clear boundaries; strong cohesion, loose coupling
- Tests as living documentation
- ADRs as decision history

## Trade-offs

| Upside | Downside |
| --- | --- |
| Compounding productivity | Can conflict with short-term performance |

## Implementation in my projects

- [ ] **Accel ERP** — _Which modules age best?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [Modifiability](./modifiability.md)
- [Cohesion & coupling](../design-principles/cohesion-coupling.md)
- [SOLID](../design-principles/solid.md)
- [Architectural Decision Records](../fundamentals/architectural-decision-records.md)

## References

- *A Philosophy of Software Design* — John Ousterhout
- *Software Engineering at Google* (2020)
