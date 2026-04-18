# Threat modeling

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Security](./README.md)

A structured exercise to enumerate the threats that apply to a system: what's valuable, who might attack it, what they might do, what you'd do about it.

## What it is

Frameworks:
- **STRIDE** — Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege
- **PASTA** — risk-centric, 7-stage
- **LINDDUN** — privacy-focused
- **Attack trees** — Schneier-style

Lightweight version: "what are we building? what can go wrong? what are we going to do? did we do a good job?"

## Why it matters

Most security investments are reactive. Threat modeling makes the ROI clearer — you find the top risks and spend on those, not on random hardening.

## Key ideas

- Do it at design time; revisit when the system changes
- Include non-security engineers; most threats are architectural
- Document assumptions explicitly (trust boundaries!)

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [OWASP Top 10](./owasp-top-10.md)
- [Zero trust](./zero-trust.md)

## References

- Adam Shostack, *Threat Modeling: Designing for Security* (2014)
- Microsoft STRIDE / threat modeling docs
