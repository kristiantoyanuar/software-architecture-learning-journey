# GitOps

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Deployment & DevOps](./README.md)

Git as the single source of truth for *desired state*. A reconciler (Argo CD, Flux) watches the repo and makes the cluster match it — no `kubectl apply` from a laptop.

## What it is

- **Pull-based** — reconciler inside the cluster pulls from git
- **Push-based** — CI pushes changes to cluster (more like traditional CD)

GitOps = IaC + declarative deploy + reconciliation loop.

## Why it matters

Every change is a PR; every state is inspectable in git. Rollbacks become `git revert`. Drift is caught automatically.

## Key ideas

- One repo per environment, or overlays (Kustomize, Helm)
- Separate app repo from config repo
- Secrets: SealedSecrets, external secret managers, SOPS
- Auditability comes free

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Infrastructure as Code](./infrastructure-as-code.md)
- [Kubernetes](./kubernetes.md)

## References

- opengitops.dev
- Argo CD / Flux docs
