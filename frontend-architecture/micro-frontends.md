# Micro-frontends

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Frontend Architecture](./README.md)

A single UI composed of independently-built, independently-deployed pieces owned by different teams — microservices for the frontend.

## What it is

Techniques: iframes (simple, limited), Module Federation (Webpack/Vite), server-side composition (Piral, Tailor, Ara). Orchestration models: route-based, component-based, page-slot.

## Why it matters

Allows multiple teams to ship frontend features independently. The cost: design consistency, auth propagation, duplicated dependencies, runtime orchestration.

## Key ideas

- Start with a design system and a shared contract before splitting
- Performance is a constant concern — duplicated React instances aren't free
- Not a default — reach for it only when one team can't keep up

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Design systems](./design-systems.md)
- [Component architecture](./component-architecture.md)
- [BFF](../patterns/backends-for-frontends.md)

## References

- Luca Mezzalira, *Building Micro-Frontends* (2022)
- micro-frontends.org
