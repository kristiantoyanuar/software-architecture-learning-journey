# SPA vs MPA

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Frontend Architecture](./README.md)

- **SPA** (Single-Page Application) — one HTML page, client-side routing, JS-rendered views.
- **MPA** (Multi-Page Application) — each navigation is a full page load, server-rendered.

## What it is

SPA trades initial load cost for rich subsequent navigation. MPA trades per-navigation cost for simplicity and SEO. Modern frameworks (Next.js, Remix, Nuxt, Astro) blur the distinction with islands and streaming.

## Why it matters

The rendering model affects SEO, accessibility, perceived performance, state management, and team structure. Picking wrong shows up at p95 latency and in Google rankings.

## Key ideas

- Time to first byte (TTFB), Time to interactive (TTI), Largest contentful paint (LCP)
- SPAs often ship too much JS — shipping less is the easiest perf win
- Hybrid models are the current default

## Implementation in my projects

- [ ] Accel ERP — _Vaadin — server-side rendered views._
- [ ] Pertamina Dashboard
- [ ] rf-board — _Next.js App Router, mostly client components with some server ones._
- [ ] Not yet implemented

## Related

- [Rendering strategies](./rendering-strategies.md)
- [JAMstack](./jamstack.md)

## References

- web.dev — Core Web Vitals
