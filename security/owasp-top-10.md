# OWASP Top 10

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Security](./README.md)

A list, updated every few years by OWASP, of the most critical web application security risks. A useful starting checklist — not a substitute for threat modeling.

## What it is

OWASP Top 10 — 2021 edition:
1. Broken Access Control
2. Cryptographic Failures
3. Injection
4. Insecure Design
5. Security Misconfiguration
6. Vulnerable and Outdated Components
7. Identification and Authentication Failures
8. Software and Data Integrity Failures
9. Security Logging and Monitoring Failures
10. Server-Side Request Forgery (SSRF)

## Why it matters

If your system is vulnerable to any of these, threat modeling exotic attackers is premature. Clear this list first.

## Key ideas

- Access control is the #1 category every edition
- Most "zero-days" are re-discoveries of these classes
- Review your app against every category at design time, not after a pen test

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [API security](./api-security.md)
- [Threat modeling](./threat-modeling.md)

## References

- owasp.org/Top10
