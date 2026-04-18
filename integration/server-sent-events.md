# Server-Sent Events (SSE)

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Integration](./README.md)

A one-way stream from server to browser over a long-lived HTTP response. Simpler than WebSockets, and sufficient when only the server needs to push.

## What it is

`Content-Type: text/event-stream`. Browser EventSource API auto-reconnects with a `Last-Event-ID` for resume. Text-only, UTF-8.

## Why it matters

Most "real-time" UX (notifications, price tickers, progress updates) is server-push only. SSE is a much lighter primitive than WebSockets.

## Key ideas

- Auto-reconnect on connection drop
- Server-side streams well with HTTP/2 multiplexing (no connection limit per host)
- Not supported in some older browsers — polyfills exist

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [WebSockets](./websockets.md)

## References

- html.spec.whatwg.org/multipage/server-sent-events.html
