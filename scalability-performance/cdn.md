# CDN

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Scalability & Performance](./README.md)

A globally-distributed network of edge caches that serves static (and increasingly dynamic) content from the POP nearest the user.

## What it is

Cloudflare, Fastly, Akamai, CloudFront, Google Cloud CDN. TLS terminated at the edge, origin request only on cache miss.

## Why it matters

Cuts latency (often from 200ms to 20ms), reduces origin load, absorbs attack traffic. Static assets on a CDN is the lowest-effort perf win there is.

## Key ideas

- Cache-Control headers drive behavior — `public, max-age=…, stale-while-revalidate`
- Purge strategy: key-based invalidation beats URL-based
- Edge compute (Workers, Lambda@Edge) pushes logic closer to users

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase Hosting is a CDN._
- [ ] Not yet implemented

## Related

- [Caching](./caching.md)
- [Load balancing](./load-balancing.md)

## References

- MDN — Cache-Control docs
