# Rendering strategies (CSR / SSR / SSG / ISR)

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Frontend Architecture](./README.md)

Where and when HTML is produced:
- **CSR** — Client-Side Rendering. Browser does it on load.
- **SSR** — Server-Side Rendering. Server builds HTML per request.
- **SSG** — Static Site Generation. Built once at build time.
- **ISR** — Incremental Static Regeneration. Static, re-generated on-demand after a TTL.

## What it is

Modern frameworks mix these per-route. A marketing page can be SSG; a product page ISR; a dashboard CSR. Next.js, Nuxt, Remix, Astro all make this a per-route decision.

## Why it matters

Picking per-route lets each page optimize for its own trade-off: content freshness, SEO, interactivity cost, personalization.

## Key ideas

- SSG for static content — unbeatable on latency and cost
- ISR for content that changes occasionally
- SSR for personalized content needing SEO
- CSR for interactive app views behind auth

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Next.js App Router; mostly CSR with server components where helpful._
- [ ] Not yet implemented

## Related

- [SPA vs MPA](./spa-vs-mpa.md)
- [CDN](../scalability-performance/cdn.md)
- [JAMstack](./jamstack.md)

## References

- Next.js rendering docs
