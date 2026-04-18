# Information hiding

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Design Principles](./README.md)

Each module should hide a design decision behind a stable interface. Callers only see *what*, never *how*.

## What it is

Parnas, 1972 — the article that arguably kicked off modular programming. The purpose of a module is not to group related code, but to **hide** a volatile decision.

## Why it matters

The interfaces you expose are promises to future-you. The more you hide behind them, the more freely you can refactor.

## Key ideas

- Hide decisions likely to change (storage format, transport, algorithm choice)
- Public API is a liability — keep it small
- "Deep modules": simple interface, substantial implementation behind it

## Trade-offs

| Upside | Downside |
| --- | --- |
| Safe internal refactoring | Abstraction cost if overused |

## Implementation in my projects

- [ ] **Accel ERP** — _Which decisions have we hidden? Which leaked?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [Cohesion & coupling](./cohesion-coupling.md)
- [SOLID → Dependency Inversion](./solid.md)
- [Law of Demeter](./law-of-demeter.md)

## References

- Parnas, "On the criteria to be used in decomposing systems into modules" (1972)
- *A Philosophy of Software Design* — Ousterhout
