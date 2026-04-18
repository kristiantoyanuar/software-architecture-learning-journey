# Peer-to-peer architecture

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Architectural Styles](./README.md)

Nodes act as both clients and servers, sharing resources and workload directly — no central coordinator. Canonical examples: BitTorrent, blockchains, WebRTC mesh calls.

## What it is

All peers equal (pure P2P), or with supernodes (hybrid P2P). Discovery happens via DHTs, gossip protocols, or bootstrap nodes.

## Why it matters

Eliminates single points of failure and central cost. Useful when trust is distributed, scale is massive, or censorship resistance matters.

## Key ideas

- Discovery and routing — DHTs (Kademlia), gossip
- Incentive design — why do peers contribute?
- Much harder to operate than client-server in the general case

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Consensus algorithms](../distributed-systems/consensus-algorithms.md)
- [Gossip / clocks](../distributed-systems/clocks-and-ordering.md)

## References

- *Distributed Systems* — van Steen & Tanenbaum
