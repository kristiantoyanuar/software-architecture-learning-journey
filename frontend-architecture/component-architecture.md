# Component architecture

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Frontend Architecture](./README.md)

How to decompose a UI into components — boundaries, composition patterns, prop shape, the difference between primitives, compositions, and pages.

## What it is

Common layering:
- **Primitives** — `Button`, `Input`, `Icon` — no business logic
- **Compositions** — `LoginForm`, `SessionCard` — combine primitives + domain logic
- **Pages / routes** — orchestrate compositions, own data fetching
- **Layouts** — header, sidebar, shell

## Why it matters

Component boundaries are module boundaries. Getting them right produces code that's easy to reuse and test; getting them wrong produces the UI equivalent of a big ball of mud.

## Key ideas

- Props = interface; keep it small and typed
- Containers vs presentational split (less rigid post-hooks, still useful)
- Colocation — co-locate files, tests, styles with the component
- Design-system primitives separate from app compositions

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Design systems](./design-systems.md)
- [State management](./state-management.md)
- [Cohesion & coupling](../design-principles/cohesion-coupling.md)

## References

- Brad Frost, *Atomic Design*
