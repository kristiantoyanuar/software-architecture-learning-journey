# Immutable infrastructure

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Deployment & DevOps](./README.md)

Never modify a running server. To "update," build a new image/container/VM, deploy it, throw the old one away.

## What it is

The opposite of long-lived servers patched over time ("pet" vs "cattle"). Containers make this trivial; AMIs / GCE images for VM-based deployments achieve the same end.

## Why it matters

Mutable servers drift. Two "identical" servers end up subtly different. Immutable infrastructure makes "works in staging but not prod" a structurally impossible class of bug.

## Key ideas

- Configuration belongs to the image build, not the running instance
- Log shipping is essential — you can't SSH into something that's gone
- Phoenix pattern: whole environments rebuilt regularly from scratch

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Containers](./containers.md)
- [Infrastructure as Code](./infrastructure-as-code.md)

## References

- Kief Morris, "ImmutableServer" — martinfowler.com
