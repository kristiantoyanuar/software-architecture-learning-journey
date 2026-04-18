# gRPC

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Integration](./README.md)

A high-performance RPC framework using HTTP/2 and Protocol Buffers: strongly-typed contracts, binary wire format, bidirectional streaming.

## What it is

Open-sourced by Google. Popular for service-to-service communication inside a cluster where performance and contract strictness matter more than browser compatibility.

## Why it matters

Lower latency and bandwidth than JSON over HTTP/1.1; contracts are compiled, not conventional. Standard choice for internal microservice APIs.

## Key ideas

- Proto IDL as the contract source of truth
- Streaming (client, server, bidirectional) built in
- Less browser-friendly; gRPC-Web bridges the gap
- Backwards-compat discipline via proto field numbering

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [REST](./rest.md)
- [Service mesh](./service-mesh.md)

## References

- grpc.io
