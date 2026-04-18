# Encryption (at rest, in transit)

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Security](./README.md)

- **In transit** — TLS for data moving between services or to clients.
- **At rest** — encrypted disks, column-level encryption, envelope encryption for database/object stores.

## What it is

Almost universally: AES-256-GCM at rest, TLS 1.2+ in transit. Key hierarchy via KMS (Cloud KMS, AWS KMS, HashiCorp Vault). Customer-managed keys (CMEK) for compliance needs.

## Why it matters

Compliance often requires it; defense in depth always argues for it. The common mistakes are about keys: where they live, who sees them, how they rotate.

## Key ideas

- Envelope encryption: KEK in KMS, DEK with the data
- Always terminate TLS at a validated endpoint (don't disable cert verification)
- Field-level encryption for extra-sensitive columns (SSN, PII)
- Key rotation plans from day one

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Google Cloud default encryption at rest; TLS everywhere in transit._
- [ ] Not yet implemented

## Related

- [Secrets management](./secrets-management.md)
- [Zero trust](./zero-trust.md)

## References

- NIST SP 800-57 — Key management
