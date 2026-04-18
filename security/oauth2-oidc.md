# OAuth 2 & OpenID Connect

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Security](./README.md)

OAuth 2 is a delegated **authorization** framework. OpenID Connect is an **authentication** layer built on top of it. Often confused — for good reason.

## What it is

OAuth 2 flows:
- **Authorization Code (+ PKCE)** — the right default for web and mobile
- **Client Credentials** — service-to-service
- **Device Code** — TVs, CLIs
- (Deprecated: Implicit, Resource Owner Password)

OIDC adds an `id_token` (signed JWT with identity claims) and the `userinfo` endpoint.

## Why it matters

Almost every auth integration you'll write uses one of these. Using them correctly (and the right flow for the right client) is high-leverage security work.

## Key ideas

- Auth Code + PKCE for public clients — Implicit is dead
- Access token ≠ ID token — don't authorize on an ID token
- Token lifetimes: short access tokens, rotated refresh tokens
- Validate issuer, audience, signature — every time

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase Auth abstracts most of this._
- [ ] Not yet implemented

## Related

- [JWT](./jwt.md)
- [SSO & SAML](./sso-saml.md)
- [API security](./api-security.md)

## References

- OAuth 2.0 RFC 6749; OAuth 2.1 draft
- OpenID Connect Core 1.0
