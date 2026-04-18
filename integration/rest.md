# REST

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Integration](./README.md)

An architectural style (Fielding, 2000) for HTTP APIs: resources addressed by URL, manipulated by HTTP verbs, stateless between calls, responses cacheable.

## What it is

Most "REST APIs" in the wild are HTTP-JSON RPC in REST clothing. True RESTful design also implies HATEOAS — which the industry has mostly dropped.

## Why it matters

Overwhelmingly the default for external APIs. Ubiquitous tooling, well-understood caching semantics, human-readable.

## Key ideas

- Resources are nouns; verbs are HTTP methods
- Idempotency is built into the verb semantics — respect them
- Status codes carry real information — don't return 200 for errors
- Versioning strategy (URL vs header) needs to be decided upfront

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Next.js API routes follow REST shape._
- [ ] Not yet implemented

## Related

- [GraphQL](./graphql.md)
- [gRPC](./grpc.md)
- [API gateway](./api-gateway.md)

## References

- Fielding, dissertation (2000), ch. 5
- *REST API Design Rulebook* — Mark Masse
