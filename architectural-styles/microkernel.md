# Microkernel (plug-in) architecture

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Architectural Styles](./README.md)

A small core system ("microkernel") with well-defined extension points, plus plug-ins that add domain-specific or customer-specific behavior.

## What it is

The shape of IDEs (VS Code, Eclipse), browsers (Chrome extensions), and many enterprise products. The core does the minimum; the plug-ins do the work.

## Why it matters

Lets a product serve diverse customers or domains without branching the core. Core team maintains the kernel; other teams (or customers) ship plug-ins.

## Key ideas

- Stable extension API — the hardest design job
- Plug-in isolation (process, sandbox, or just convention)
- Versioning the core without breaking plug-ins

## Implementation in my projects

- [ ] Accel ERP — _Any plug-in / extension model?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Modular monolith](./modular-monolith.md)
- [Dependency Injection](../patterns/dependency-injection.md)

## References

- *Fundamentals of Software Architecture* — ch. 12
