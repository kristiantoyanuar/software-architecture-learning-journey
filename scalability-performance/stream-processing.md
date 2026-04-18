# Stream processing

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Scalability & Performance](./README.md)

Process unbounded event streams as they arrive — windowed aggregations, joins, stateful transformations — with latencies in seconds, not hours.

## What it is

Kafka Streams, Apache Flink, Apache Beam (Dataflow), Spark Structured Streaming. Generalizes pipes-and-filters across a distributed cluster.

## Why it matters

Real-time analytics, fraud detection, live dashboards, CDC consumers. Replaces overnight-batch pipelines with continuous ones.

## Key ideas

- Event time vs processing time — and the difference matters
- Windowing (tumbling, sliding, session) for aggregations over time
- Watermarks for late-arriving data
- Stateful operators need checkpointing for fault tolerance

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Event streaming](../integration/event-streaming.md)
- [Pipes and filters](../architectural-styles/pipes-and-filters.md)

## References

- *Streaming Systems* — Akidau, Chernyak, Lax (2018)
