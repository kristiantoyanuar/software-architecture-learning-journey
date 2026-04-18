# Pipes and filters

> **Status:** `stub` · **Difficulty:** 🟢 Beginner · **Category:** [Architectural Styles](./README.md)

A stream of data flows through a linear sequence of independent filters, each of which transforms the data and passes it to the next via a pipe.

## What it is

The Unix shell's model: `cat log | grep ERROR | sort | uniq -c`. Each filter is independent, composable, and unaware of the others.

## Why it matters

Composable, testable per-stage, easy to reason about. Natural fit for ETL, compilers, stream processing, request pipelines.

## Key ideas

- Filters are stateless or local-stateful; shared state is a smell
- Uniform pipe format lets filters be swapped freely
- Most modern stream processors (Beam, Flink, Spark Structured Streaming) generalize this

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _ETL pipeline is literally pipes-and-filters._
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Stream processing](../scalability-performance/stream-processing.md)
- [Async processing](../scalability-performance/async-processing.md)

## References

- POSA vol. 1 — Buschmann et al.
