# Infrastructure as Code (IaC)

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Deployment & DevOps](./README.md)

Describe infrastructure (VMs, networks, databases, secrets, permissions) in version-controlled code — apply it idempotently — rather than click-opsing it in a console.

## What it is

Declarative: Terraform, Pulumi, AWS CloudFormation, GCP Deployment Manager, Kubernetes YAML. Imperative: Ansible, Chef, Puppet. Declarative is the modern default.

## Why it matters

Click-ops environments drift, can't be rebuilt, can't be reviewed, can't be audited. IaC makes infra a diff, a PR, a history.

## Key ideas

- State file management matters (remote, locked, encrypted)
- Modularity: reusable modules beat copy-paste
- Plan first, apply second — review diff before touching prod
- Drift detection and correction

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _firebase.json for hosting/functions config; no Terraform._
- [ ] Not yet implemented

## Related

- [GitOps](./gitops.md)
- [Immutable infrastructure](./immutable-infrastructure.md)

## References

- *Infrastructure as Code* — Kief Morris (2nd ed., 2020)
