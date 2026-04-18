# Event streaming

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Integration](./README.md)

A durable, ordered, replayable log of events. Unlike a queue, the log is retained; new consumers can rewind and re-read history.

## What it is

Kafka is the canonical implementation; Pulsar, Kinesis, Redpanda are in the same family. The log is the source of truth; consumers track their own position (offset).

## Why it matters

Makes events durable infrastructure rather than fleeting messages. Powers CDC, event sourcing, reactive read-model rebuilds, and stream processing pipelines.

## Key ideas

- Partitioning for parallelism; key determines partition
- Consumer groups for scaling; each partition assigned to one consumer in the group
- Retention by time or size; compaction keeps only the latest per key
- Exactly-once within Kafka is feasible; end-to-end requires work

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Pub/Sub](./pub-sub.md)
- [Event Sourcing](../patterns/event-sourcing.md)
- [CDC](../data/change-data-capture.md)
- [Stream processing](../scalability-performance/stream-processing.md)

## References

- Jay Kreps, "The Log: What every software engineer should know about real-time data's unifying abstraction" (2013)
