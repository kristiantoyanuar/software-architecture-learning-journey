# Architectural Decision Records (ADRs)

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Fundamentals](./README.md)

A short markdown file capturing a single architectural decision: the context, the choice, and the consequences.

## What it is

Popularized by Michael Nygard (2011). Typical template: **Title / Status / Context / Decision / Consequences**. Stored in-repo alongside the code the decision affects.

## Why it matters

The *why* of an architecture evaporates within months. ADRs preserve the reasoning so future maintainers (often future-you) don't relitigate settled questions or — worse — quietly reverse them.

## Key ideas

- Immutable once accepted; superseded by a new ADR, never edited
- Small scope: one decision per record
- Stored in-repo under `docs/adr/` (or similar), numbered sequentially

## Trade-offs

| Upside | Downside |
| --- | --- |
| Durable context for future maintainers | Writing discipline required |
| Low ceremony | Easy to skip when "obvious" |

## Implementation in my projects

- [ ] **Accel ERP** — _Do we have ADRs? Where?_
- [ ] **Pertamina Dashboard** — _…_
- [ ] **rf-board** — _…_
- [ ] Not yet implemented

## Example

```markdown
# ADR-0007: Use Firestore over Cloud SQL for session data

## Status
Accepted — 2025-11-02

## Context
Read-heavy, low-latency, offline-capable clients. Data model is naturally hierarchical…

## Decision
Use Firestore as the primary store for session and member data.

## Consequences
+ Real-time subscriptions out of the box.
+ Offline sync for mobile.
− No joins; read-model shape has to be denormalized.
− Pricing tied to document reads — watch fan-out.
```

## Related

- [What is software architecture?](./what-is-software-architecture.md)
- [Trade-off analysis](./trade-off-analysis.md)
- [Evolutionary architecture](./evolutionary-architecture.md)

## References

- Michael Nygard, "Documenting Architecture Decisions" (2011)
- adr.github.io — templates and tooling
