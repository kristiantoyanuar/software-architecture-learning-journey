# Configuration management

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Deployment & DevOps](./README.md)

Externalize configuration (connection strings, feature flags, tuning knobs) from code, keep it per-environment, inject it at runtime — never commit it to source.

## What it is

Twelve-Factor Factor III: Config. Layered sources: env vars, config files, secret stores, remote config services.

## Why it matters

Config baked into code means a rebuild to change anything. Config in source means secrets in git. Externalized config is the minimum-viable deploy hygiene.

## Key ideas

- Env vars are the common denominator
- Secrets live in secret managers, not env vars that get logged
- Remote config (LaunchDarkly, Consul, Firebase Remote Config) for runtime changes
- Default values so "no config" still works in dev

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firebase Functions config / Secret Manager._
- [ ] Not yet implemented

## Related

- [Secrets management](../security/secrets-management.md)
- [Feature flags](../reliability-resilience/feature-flags.md)
- [12-factor app](../cloud/12-factor-app.md)

## References

- 12factor.net
