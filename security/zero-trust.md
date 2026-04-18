# Zero Trust

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Security](./README.md)

A security model that treats no network location as trusted. Every request — inside the VPC or outside — authenticates, authorizes, and is mTLS-encrypted. "Never trust, always verify."

## What it is

The opposite of the perimeter ("castle and moat") model. Originally Forrester, popularized by Google's BeyondCorp.

## Why it matters

Perimeter security fails once an attacker is inside. Zero trust limits blast radius by requiring proof of identity for every interaction, not just at the VPN boundary.

## Key ideas

- Strong identity for both users and workloads (SPIFFE/SPIRE)
- mTLS between services as default
- Per-request authorization, not per-session
- Continuous verification (device posture, context)

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Service mesh](../integration/service-mesh.md) — implementation substrate
- [AuthN vs AuthZ](./authn-vs-authz.md)

## References

- Google BeyondCorp papers
- NIST SP 800-207 — Zero Trust Architecture
