# Containers

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Deployment & DevOps](./README.md)

A packaging format and runtime isolation primitive: an image is a filesystem + process spec; a container is an isolated process running from that image.

## What it is

Linux kernel primitives (namespaces, cgroups, overlayfs) wrapped by Docker, containerd, Podman. Images built from a Dockerfile, distributed via registries (Docker Hub, GCR, ECR).

## Why it matters

"It works on my machine" finally stopped being a joke. Containers give you reproducible deploys across environments without VM overhead.

## Key ideas

- Images are layered; build smaller bases (distroless, Alpine where viable)
- Multi-stage builds to separate build-time and runtime deps
- Run as non-root; drop capabilities; read-only FS where possible
- OCI standards decouple images from any one runtime

## Implementation in my projects

- [ ] Accel ERP — _Cloud Run runs containers._
- [ ] Pertamina Dashboard
- [ ] rf-board — _Functions are containerized under the hood; you don't see it._
- [ ] Not yet implemented

## Related

- [Kubernetes](./kubernetes.md)
- [Immutable infrastructure](./immutable-infrastructure.md)

## References

- OCI specification
- *Docker Deep Dive* — Nigel Poulton
