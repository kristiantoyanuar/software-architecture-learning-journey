# Design systems

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Frontend Architecture](./README.md)

A shared library of design tokens (colors, spacing, typography), components, and patterns — plus documentation — that keeps multiple products (or teams) visually and behaviorally consistent.

## What it is

Implementations range from a shared CSS + Figma library to full component libraries (shadcn/ui, Radix, Material UI, Chakra, internal equivalents). Storybook is the standard documentation/playground tool.

## Why it matters

Without one, every team re-invents buttons, inconsistently. With one, you ship faster and more consistently — if the system is maintained as a first-class product.

## Key ideas

- Tokens first (theme, dark mode, branding)
- Accessibility built in — Radix / Reach / ARIA Authoring Practices
- Versioning is real — treat the design system as a library with semver
- Documentation through Storybook beats hand-written docs

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _shadcn/ui components, tailwind tokens._
- [ ] Not yet implemented

## Related

- [Component architecture](./component-architecture.md)
- [Micro-frontends](./micro-frontends.md)

## References

- Brad Frost, *Atomic Design*
- Storybook docs
