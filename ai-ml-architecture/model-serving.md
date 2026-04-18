# Model serving

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [AI / ML Architecture](./README.md)

Deploy a trained model behind an API so applications can call it at low latency and high availability.

## What it is

Patterns:
- **Hosted API** — OpenAI, Anthropic, Vertex AI, Bedrock. Usage-priced, no ops.
- **Managed serving** — SageMaker, Vertex AI Endpoints. You upload the model; they run it.
- **Self-hosted** — Triton, TorchServe, vLLM, Ray Serve. Full control, full ops.

## Why it matters

For LLMs, hosted is almost always the right answer. For bespoke traditional ML models, self-hosted on a managed platform (SageMaker, Vertex) is the pragmatic middle.

## Key ideas

- Cold starts are real — keep at least one replica warm on hot paths
- Batching improves throughput dramatically; use server-side batching where available
- GPU utilization matters for cost — profile it
- Versioning: shadow traffic, canary, rollback

## Implementation in my projects

- [ ] Accel ERP — _Spring AI wraps hosted models._
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [ML pipelines](./ml-pipelines.md)
- [Canary deployment](../reliability-resilience/canary-deployment.md)

## References

- Vertex AI / Bedrock / SageMaker docs
