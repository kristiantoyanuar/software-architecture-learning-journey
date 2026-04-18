# Rate limiting

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Scalability & Performance](./README.md)

Cap the rate at which a client (IP, user, API key, tenant) can hit your service — to protect capacity, enforce fairness, and limit abuse.

## What it is

Algorithms:
- **Fixed window** — count per time bucket; boundary-effect bursts
- **Sliding window** — weighted average across the boundary
- **Token bucket** — tokens refill at a rate; requests consume one
- **Leaky bucket** — queue drains at a rate

## Why it matters

One runaway client can saturate a shared service. Rate limits are the first line of defense for availability and cost control.

## Key ideas

- Per-client, per-endpoint, per-tenant — often all three
- Communicate via `429 Too Many Requests` + `Retry-After`
- Distributed rate limiting: Redis INCR with expiry is the usual implementation
- Separate protective (anti-abuse) and contractual (pricing tier) limits

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [API gateway](../integration/api-gateway.md)
- [Backpressure](./backpressure.md)

## References

- Stripe engineering blog, "Scaling your API with rate limiters"
