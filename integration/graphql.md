# GraphQL

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Integration](./README.md)

A query language for APIs: clients specify exactly the shape of the data they want; the server returns it in a single round-trip.

## What it is

Schema-first, strongly-typed, single endpoint. Supports queries (reads), mutations (writes), and subscriptions (real-time push). Introspection is built in.

## Why it matters

Fits multi-client scenarios (web, mobile, partners) where each wants a different slice of the same data. Reduces over-fetching and under-fetching that REST endpoints cause.

## Key ideas

- N+1 query problem is the dominant pitfall — use DataLoader or equivalent
- Authorization is per-field, not per-endpoint
- Caching is harder than REST (no URL-keyed cache)
- Persisted queries to mitigate arbitrary query cost

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [REST](./rest.md)
- [Backends for Frontends](../patterns/backends-for-frontends.md)

## References

- graphql.org
- Marc-André Giroux, *Production Ready GraphQL*
