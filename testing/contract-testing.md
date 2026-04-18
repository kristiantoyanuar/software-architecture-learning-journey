# Contract testing

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Testing](./README.md)

Instead of running consumer and provider together end-to-end, record the shape the consumer expects (a "contract") and verify the provider satisfies it on every build.

## What it is

Pact is the dominant tool. Consumer-driven: consumers publish contracts; providers run them. Provider-driven: provider publishes the OpenAPI spec; consumers validate.

## Why it matters

E2E tests across microservices scale poorly; contract tests give you confidence that producers and consumers still agree without running them together.

## Key ideas

- Consumer-driven contracts for multi-consumer services
- Broker infrastructure for contract sharing (Pact Broker)
- CI gate: no deploy if contracts break
- Schema registries for event-driven systems play a similar role

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Integration testing](./integration-testing.md)
- [Microservices](../architectural-styles/microservices.md)

## References

- docs.pact.io
