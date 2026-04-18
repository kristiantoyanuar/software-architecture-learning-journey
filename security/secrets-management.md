# Secrets management

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Security](./README.md)

Store, rotate, and distribute API keys, DB passwords, private keys, and tokens without baking them into code, images, or logs.

## What it is

HashiCorp Vault, AWS Secrets Manager, Google Secret Manager, Kubernetes Sealed Secrets. Secrets fetched at runtime, never stored in source or CI variables that persist.

## Why it matters

Secrets in source control (and image layers, and logs) are the #1 credential leak vector. A managed secret store is the first-line mitigation.

## Key ideas

- Short-lived secrets via dynamic issuance (DB user per session, cloud token per request)
- Rotation cadence with automated propagation
- No plaintext secrets in env vars that get logged or exported
- Detect leaks in CI (git-secrets, trufflehog)

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase Functions config + Secret Manager for external keys._
- [ ] Not yet implemented

## Related

- [Encryption](./encryption.md)
- [CI/CD](../deployment-devops/ci-cd.md)

## References

- HashiCorp Vault / GCP Secret Manager docs
