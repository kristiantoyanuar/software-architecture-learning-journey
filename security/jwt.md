# JWT

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Security](./README.md)

JSON Web Token — a signed (and optionally encrypted) JSON payload, URL-safe, used primarily to carry identity or authorization claims across systems.

## What it is

Three base64url parts: header.payload.signature. Signed with HMAC (shared secret) or RSA/ECDSA (asymmetric). Payload contains claims (`sub`, `iss`, `aud`, `exp`, `iat`, custom).

## Why it matters

Ubiquitous in API authentication. Misused just as often — alg=none, missing signature verification, treating JWTs as sessions, stuffing too much into the token.

## Key ideas

- **Always** verify signature + `iss` + `aud` + `exp`
- Revocation is hard — short lifetimes and refresh tokens are the usual answer
- JWT is not encrypted by default — don't put secrets in claims
- Rotate signing keys; support key IDs (`kid`)

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase ID tokens are JWTs._
- [ ] Not yet implemented

## Related

- [OAuth 2 & OIDC](./oauth2-oidc.md)
- [API security](./api-security.md)

## References

- RFC 7519 — JSON Web Token
- Auth0 / Okta JWT guides
