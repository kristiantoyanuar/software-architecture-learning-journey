# Premature optimization

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Anti-patterns](./README.md)

Optimizing code or architecture for performance, scale, or generality before you have evidence you need it — at the cost of clarity, speed, and often correctness.

## What it is

Knuth's famous line: "premature optimization is the root of all evil." Usually invoked as an excuse to skip useful work; the original context is specifically about *micro*-optimization over clarity.

## Why it matters

The cost of premature optimization is real: worse design, harder changes, more bugs. But so is the cost of permanent under-investment in non-functional requirements. The question is evidence.

## Key ideas

- Measure before optimizing — profile is your first tool
- "Design for 10×, not 100×" — leave room without over-engineering
- Some things are foundation, not optimization (observability, security, testability)
- Reversibility matters: defer optimization only if the design allows it later

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [DRY, KISS, YAGNI](../design-principles/dry-kiss-yagni.md)
- [Performance](../quality-attributes/performance.md)
- [Evolutionary architecture](../fundamentals/evolutionary-architecture.md)

## References

- Knuth, "Structured Programming with go to Statements" (1974) — the full quote in context
