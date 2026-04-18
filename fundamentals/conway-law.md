# Conway's Law

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Fundamentals](./README.md)

*"Any organization that designs a system will produce a design whose structure is a copy of the organization's communication structure."* — Melvin Conway, 1968.

## What it is

An empirical observation, not a prescription. Team boundaries become module boundaries. Communication overhead across team boundaries becomes API overhead across service boundaries.

## Why it matters

You can't design a microservices architecture in a team that only has one squad. You can't ship a monolith when three teams own different layers and deploy independently. Architecture and org design are the same problem.

## Key ideas

- The "inverse Conway maneuver": design the org to produce the architecture you want
- Team Topologies (Skelton & Pais) formalizes stream-aligned, platform, enabling, complicated-subsystem teams
- Cognitive load as the real scaling limit, not headcount

## Trade-offs

| Upside | Downside |
| --- | --- |
| Predicts architectural friction early | Reorgs are costly and political |

## Implementation in my projects

- [ ] **Accel ERP** — _Does the module boundary match the team boundary? Where does it not?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _Solo project — Conway's Law is degenerate here._
- [ ] Not yet implemented

## Related

- [Microservices](../architectural-styles/microservices.md)
- [Bounded Context](../domain-driven-design/bounded-context.md)

## References

- Melvin Conway, "How Do Committees Invent?" (1968)
- Skelton & Pais, *Team Topologies* (2019)
