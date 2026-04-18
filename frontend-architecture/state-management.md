# State management

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Frontend Architecture](./README.md)

How data lives in a frontend app — and how components read, write, and stay in sync with it.

## What it is

Categories:
- **Local state** — `useState`, component-owned
- **Shared UI state** — Context, Zustand, Jotai
- **Server state** — TanStack Query, SWR, RTK Query (caching remote data)
- **Global app state** — Redux, Zustand, MobX
- **URL state** — query params, the cheapest and most shareable

## Why it matters

Most "state management is hard" pain comes from shoving everything into one bucket. Once you split server state, local state, URL state, and app state, each is manageable.

## Key ideas

- Server state is not app state — it's a cache of remote data
- URL state for anything user-sharable (filters, selections)
- Reach for global state last, not first
- Derivation over duplication

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Local hooks for Firestore data; URL for routing; no global store._
- [ ] Not yet implemented

## Related

- [Component architecture](./component-architecture.md)

## References

- Kent C. Dodds, "Application State Management with React"
- TanStack Query docs
