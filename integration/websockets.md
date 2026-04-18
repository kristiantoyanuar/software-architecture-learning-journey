# WebSockets

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Integration](./README.md)

A persistent, bidirectional TCP-like channel between browser and server over a single upgraded HTTP connection — for real-time, low-latency messaging.

## What it is

After the initial handshake, both sides can send frames at any time. The usual transport for chat, live dashboards, multiplayer games, collaborative editing.

## Why it matters

The only practical browser-compatible option for truly bidirectional real-time. Alternatives (SSE, long-polling) trade bidirectionality or latency for simplicity.

## Key ideas

- Stateful connection — sticky routing, horizontal scaling tricky
- No built-in reconnection or auth semantics; you build them
- Higher-level frameworks: Socket.IO, SignalR, Phoenix Channels
- Server-Sent Events is often enough — reach for WS only when you need client→server push

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firestore real-time listeners play this role without exposing WS directly._
- [ ] Not yet implemented

## Related

- [Server-Sent Events](./server-sent-events.md)
- [Sync vs async](./sync-vs-async.md)

## References

- RFC 6455 — The WebSocket Protocol
