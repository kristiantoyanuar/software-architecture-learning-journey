# Ubiquitous language

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Domain-Driven Design](./README.md)

A shared vocabulary used consistently by developers, domain experts, and documentation — *and by the code*.

## What it is

If the business calls it a "policy renewal," the class is `PolicyRenewal`, the table is `policy_renewal`, the event is `PolicyRenewed`, the conversation is "policy renewal". No translation layer in anyone's head.

## Why it matters

Most production bugs with a long hunt-down time turn out to be translation mismatches between the business meaning and the implementation vocabulary.

## Key ideas

- One term per concept within a bounded context
- Terms change meaning across contexts — that's fine, but make it explicit
- If the language is wrong, the code is wrong — update both together

## Implementation in my projects

- [ ] Accel ERP — _Where does our vocabulary match the business? Where does it drift?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Bounded Context](./bounded-context.md)
- [DDD overview](./ddd-overview.md)

## References

- Eric Evans, *Domain-Driven Design* (2003), ch. 2
