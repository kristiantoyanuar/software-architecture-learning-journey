# ML pipelines

> **Status:** `stub` · **Difficulty:** 🔴 Advanced · **Category:** [AI / ML Architecture](./README.md)

The repeatable, versioned workflow for producing a model: ingest → feature engineering → train → evaluate → register → deploy — all orchestrated and reproducible.

## What it is

Tools: Kubeflow, Vertex AI Pipelines, SageMaker Pipelines, MLflow, Metaflow, Airflow (general-purpose).

## Why it matters

Untracked, by-hand model training is how you end up unable to reproduce the model in production. Pipelines make training a first-class, auditable artifact.

## Key ideas

- Data versioning (DVC, LakeFS) matters as much as code versioning
- Model registry for traceability
- Feature stores (Feast, Tecton) to avoid train/serve skew
- Monitor drift in production features, not just model performance

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard — _ETL pipeline is ML-pipeline-shaped._
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Model serving](./model-serving.md)
- [Stream processing](../scalability-performance/stream-processing.md)
- [Pipes and filters](../architectural-styles/pipes-and-filters.md)

## References

- *Designing Machine Learning Systems* — Chip Huyen (2022)
