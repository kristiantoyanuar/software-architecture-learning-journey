# SSO & SAML

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Security](./README.md)

Single Sign-On: one identity provider authenticates the user once; multiple applications accept that session. SAML and OIDC are the two protocols enterprises use to wire it up.

## What it is

- **SAML 2.0** — XML-based, dominant in enterprise B2B. Assertions signed by the IdP; SP validates.
- **OIDC** — modern equivalent; smaller, JSON, mobile-friendly.

The flow pattern is the same: SP → redirect to IdP → authenticate → signed response → SP trusts it.

## Why it matters

Enterprise customers *require* SSO. Supporting it (and doing it safely) is often a gating feature for B2B SaaS.

## Key ideas

- IdP metadata exchange — certificates, endpoints, bindings
- SAML XML signature wrapping attacks — use vetted libraries
- Just-in-Time provisioning on first login
- SCIM for the lifecycle (create/deactivate users) beyond auth

## Implementation in my projects

- [ ] Accel ERP — _Enterprise SSO need?_
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [OAuth 2 & OIDC](./oauth2-oidc.md)
- [AuthN vs AuthZ](./authn-vs-authz.md)

## References

- SAML 2.0 Core spec
- SCIM RFCs (7642, 7643, 7644)
