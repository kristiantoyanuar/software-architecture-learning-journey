# Kubernetes

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Deployment & DevOps](./README.md)

A container orchestrator: given a declarative spec of desired state (pods, services, deployments), the control loop makes the cluster match it.

## What it is

Core concepts: Pod, ReplicaSet, Deployment, Service, Ingress, ConfigMap, Secret, Namespace. Plus: StatefulSet, DaemonSet, Job, CronJob, CRD, Operator.

## Why it matters

The de facto standard for container orchestration. Powerful, complex, often over-adopted. For small teams, serverless / Cloud Run / ECS is often a better fit.

## Key ideas

- Declarative spec + control loop
- Labels and selectors are the coordination mechanism
- Operators extend the control plane via CRDs
- Cognitive overhead is real — prefer managed K8s (GKE, EKS, AKS)

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Containers](./containers.md)
- [Service mesh](../integration/service-mesh.md)
- [GitOps](./gitops.md)

## References

- kubernetes.io docs
- *Kubernetes in Action* — Marko Lukša
