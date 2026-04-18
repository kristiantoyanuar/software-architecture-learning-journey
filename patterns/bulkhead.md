# Bulkhead

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Patterns](./README.md)

Partition system resources (threads, connections, memory) so that a failure or saturation in one partition doesn't sink the whole system — named after the compartments in a ship's hull.

## What it is

Thread pools per downstream dependency, separate connection pools per subsystem, separate service instances per tenant class. The partitions contain the blast radius.

## Why it matters

Without bulkheads, a slow third-party API ties up every worker thread and the entire service becomes unresponsive — even to requests that don't need that dependency.

## Key ideas

- Semaphores for cheap in-process bulkheading
- Separate deployments for hard isolation (with cost)
- Pair with circuit breakers for the full stability story

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Circuit breaker](./circuit-breaker.md)
- [Fault tolerance](../reliability-resilience/fault-tolerance.md)

## References

- Nygard, *Release It!* (2nd ed., 2018)
