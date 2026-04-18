# RAG — Retrieval-Augmented Generation

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [AI / ML Architecture](./README.md)

Instead of fine-tuning or relying on the model's static knowledge, retrieve relevant documents from a knowledge base at query time and include them in the prompt.

## What it is

Indexing pipeline: documents → chunks → embeddings → vector DB. Query pipeline: user query → embedding → top-k retrieval → rerank → prompt assembly → LLM call.

## Why it matters

Gives the model knowledge it wasn't trained on (your docs, your data), with citations, at a fraction of the cost of fine-tuning — and without stale-knowledge problems.

## Key ideas

- Chunking strategy drives quality more than almost anything else
- Rerank after vector search — bi-encoder for recall, cross-encoder for precision
- Hybrid retrieval: BM25 + dense embeddings beats either alone
- Cite sources; hallucinations on facts are unacceptable

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [Vector databases](./vector-databases.md)
- [LLM application patterns](./llm-application-patterns.md)

## References

- Lewis et al., "Retrieval-Augmented Generation" (2020)
- Anthropic & OpenAI RAG cookbooks
