# DRY, KISS, YAGNI

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Design Principles](./README.md)

Three short slogans that together cover most everyday design mistakes.

## What it is

- **DRY** — Don't Repeat Yourself. Every piece of knowledge should have one authoritative representation.
- **KISS** — Keep It Simple, Stupid. Prefer the simplest design that works.
- **YAGNI** — You Aren't Gonna Need It. Don't build for hypothetical future requirements.

## Why it matters

All three target the same failure: premature commitment. DRY to a wrong abstraction couples unrelated code; over-engineering adds surface area; speculative flexibility creates dead weight.

## Key ideas

- DRY is about *knowledge*, not characters — two identical-looking lines encoding different rules aren't a duplication
- "Rule of three": wait for the third occurrence before extracting
- Simple ≠ easy (Hickey). Simple = fewer interleaved concerns
- YAGNI is about *features*, not infrastructure — adding tests isn't speculative

## Trade-offs

| Upside | Downside |
| --- | --- |
| Less code, faster changes | Misapplied DRY creates coupling |

## Implementation in my projects

- [ ] **Accel ERP** — _A DRY violation I regret extracting? A YAGNI I wish I'd respected?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [Separation of concerns](./separation-of-concerns.md)
- [Cohesion & coupling](./cohesion-coupling.md)

## References

- *The Pragmatic Programmer* — Hunt, Thomas (DRY)
- Rich Hickey, "Simple Made Easy"
