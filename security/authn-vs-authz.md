# AuthN vs AuthZ

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Security](./README.md)

**Authentication** — proving who you are. **Authorization** — determining what you can do. Two different problems, constantly conflated.

## What it is

- AuthN: login, password, MFA, SSO, JWT validation. Output: "you are user X."
- AuthZ: roles, policies, ACLs, OPA. Output: "user X can/cannot perform action Y on resource Z."

## Why it matters

Most security bugs are in AuthZ, not AuthN. Logging people in correctly is routine; deciding what they're allowed to do once in is where the real surface lives.

## Key ideas

- AuthN happens at the edge; AuthZ happens everywhere
- Never "authorize by URL" — authorize by resource and action
- Least privilege by default; explicit deny; audit allowed actions

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase Auth for AuthN; Firestore rules for AuthZ._
- [ ] Not yet implemented

## Related

- [OAuth 2 & OIDC](./oauth2-oidc.md)
- [RBAC vs ABAC](./rbac-abac.md)
- [Zero trust](./zero-trust.md)

## References

- NIST SP 800-63 — Digital Identity Guidelines
