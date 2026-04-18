# The Twelve-Factor App

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Cloud](./README.md)

Twelve prescriptions, written by Heroku engineers, for apps that deploy cleanly on modern cloud/PaaS platforms. Dated in specifics, sound in spirit.

## What it is

1. Codebase — one codebase, many deploys
2. Dependencies — explicitly declared
3. Config — in the environment
4. Backing services — attached resources
5. Build, release, run — separate stages
6. Processes — stateless
7. Port binding — self-contained
8. Concurrency — scale out via the process model
9. Disposability — fast startup, graceful shutdown
10. Dev/prod parity
11. Logs — treat as event streams
12. Admin processes — one-off tasks

## Why it matters

If your app violates several of these, it will fight cloud deployment. If it honors them, most platforms will accept it with minimal effort.

## Key ideas

- The *spirit* matters more than literal compliance
- "Beyond the 12 factors" (Pivotal) extends for microservices

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Cloud-native principles](./cloud-native.md)
- [Configuration management](../deployment-devops/configuration-management.md)
- [Stateless vs stateful](../scalability-performance/stateless-vs-stateful.md)

## References

- 12factor.net
