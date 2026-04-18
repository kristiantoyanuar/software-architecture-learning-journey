# Change Data Capture (CDC)

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [Data](./README.md)

Stream every change from a source database as events — typically by reading the write-ahead log — so downstream systems can react without polling or coupling to the schema.

## What it is

Tools: Debezium, AWS DMS, Google Datastream, Kafka Connect. The source DB becomes an event producer without the application emitting events itself.

## Why it matters

Decouples downstream consumers from the source DB. Makes it practical to feed read models, search indexes, data lakes, and microservice migrations from a legacy DB with zero application changes.

## Key ideas

- Log-based CDC is the only reliable flavor; trigger-based is brittle
- Events have ordering per row, not across rows
- Combine with Outbox to convert application intent into event semantics
- Strangler-fig migrations lean heavily on CDC

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _SAP → BigQuery; is it CDC or batch?_
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Outbox pattern](../patterns/outbox-pattern.md)
- [Strangler Fig](../patterns/strangler-fig.md)
- [Event streaming](../integration/event-streaming.md)

## References

- Debezium docs
- Kleppmann, *Designing Data-Intensive Applications*, ch. 11
