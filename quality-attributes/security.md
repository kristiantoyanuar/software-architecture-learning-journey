# Security (as a quality attribute)

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Quality Attributes](./README.md)

The system's ability to protect itself against unauthorized access, misuse, and data disclosure — by design, not by patching.

## What it is

Security cuts across every layer — network, application, data, identity, supply chain, ops. As a quality attribute, it's the posture of the whole system, not a specific feature.

## Why it matters

Security decisions made late are security decisions made poorly. The cheapest time to fix a vulnerability is before the architecture ossifies around it.

## Key ideas

- CIA triad: confidentiality, integrity, availability
- Defense in depth
- Least privilege by default
- Threat model before you mitigate

## Trade-offs

| Upside | Downside |
| --- | --- |
| Risk reduction, compliance | UX friction, dev velocity |

## Implementation in my projects

- [ ] **Accel ERP** — _Tenant isolation model?_
- [ ] **Pertamina Dashboard** — _Data classification?_
- [ ] **rf-board** — _Firestore rules — where are the gaps?_
- [ ] Not yet implemented

## Related

- [Security category](../security/)
- [Zero Trust](../security/zero-trust.md)
- [OWASP Top 10](../security/owasp-top-10.md)

## References

- *Threat Modeling: Designing for Security* — Adam Shostack
