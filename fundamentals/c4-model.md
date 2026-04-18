# The C4 model

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Fundamentals](./README.md)

A lightweight, four-level hierarchical way to diagram software: **Context → Container → Component → Code**.

## What it is

Created by Simon Brown. Each level zooms in one step: who uses the system (Context), what runs (Container), what lives inside a container (Component), and the code structure (Code, usually auto-generated).

## Why it matters

UML is too heavy, napkin diagrams are too ambiguous, box-and-line freeform is too inconsistent across teams. C4 picks a readable middle.

## Key ideas

- Four levels, stop zooming when the audience no longer needs more detail
- Explicit element types: Person, Software System, Container, Component
- Relationships are labeled with purpose and protocol
- Notation is informal; clarity over fidelity

## Trade-offs

| Upside | Downside |
| --- | --- |
| Easy to learn, consistent across teams | Can feel rigid for novel structures |
| Works with plain text tooling (Structurizr, Mermaid) | Weak at dynamic / runtime views |

## Implementation in my projects

- [ ] **Accel ERP** — _Would a Context + Container diagram help onboard new devs?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Related

- [Architectural Decision Records](./architectural-decision-records.md)
- [Architecture vs. design](./architecture-vs-design.md)

## References

- c4model.com
- Simon Brown, *The C4 Model for Visualising Software Architecture*
