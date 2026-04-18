# JAMstack

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Frontend Architecture](./README.md)

JavaScript, APIs, Markup — an architecture where the frontend is pre-built static HTML (deployed to a CDN), and dynamic behavior comes from client-side JS calling APIs.

## What it is

Netlify, Vercel, Cloudflare Pages, Firebase Hosting all fit. Content often sourced from a headless CMS. SSG + CDN + serverless functions as the three pillars.

## Why it matters

Aggressive performance (CDN-delivered HTML), simple deploys, strong scaling characteristics, low cost at idle. A good fit for marketing sites, docs, blogs, many SaaS dashboards.

## Key ideas

- Pre-rendering as default
- Fall back to SSR / ISR for per-user content
- "Serverless" for the dynamic bits; often that's enough
- Not a fit for heavily-personalized, real-time apps (use SSR / streaming)

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase Hosting + Functions; close to JAMstack shape._
- [ ] Not yet implemented

## Related

- [Rendering strategies](./rendering-strategies.md)
- [CDN](../scalability-performance/cdn.md)
- [Serverless architecture](../architectural-styles/serverless-architecture.md)

## References

- jamstack.org
