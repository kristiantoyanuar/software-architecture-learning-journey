# API security

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Security](./README.md)

The specific subset of security practices that matter most for HTTP/RPC APIs — whether public or internal.

## What it is

OWASP API Security Top 10 (separate from OWASP Web Top 10). Heavy overlap with access control, auth, rate limiting, input validation, logging.

## Why it matters

APIs are now the primary attack surface. Broken Object Level Authorization (BOLA) — giving out records by ID without authz — is the dominant real-world API bug class.

## Key ideas

- Authorize per-object, not just per-endpoint (BOLA is #1 for a reason)
- Validate input at the edge; never trust payloads
- Rate limit per user *and* per IP
- Keep the attack surface small — don't ship endpoints you don't need
- Audit log every state-changing call

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [OWASP Top 10](./owasp-top-10.md)
- [JWT](./jwt.md)
- [API gateway](../integration/api-gateway.md)
- [Rate limiting](../scalability-performance/rate-limiting.md)

## References

- owasp.org/API-Security
