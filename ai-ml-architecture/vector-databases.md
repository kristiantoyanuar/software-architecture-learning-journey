# Vector databases

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [AI / ML Architecture](./README.md)

Databases optimized for storing and searching high-dimensional vectors (embeddings), with approximate nearest-neighbor (ANN) indices.

## What it is

Dedicated: Pinecone, Weaviate, Qdrant, Milvus, Chroma.
Extensions: pgvector (Postgres), Redis, Elasticsearch, MongoDB Atlas Vector Search, BigQuery vector search.

ANN algorithms: HNSW, IVF, ScaNN, PQ — trade recall for latency.

## Why it matters

The retrieval layer of any RAG or semantic-search system. Not strictly necessary for small corpora (linear scan is fine), but essential for millions of vectors.

## Key ideas

- pgvector is often the pragmatic default — already in your stack
- Pure vector DBs are faster at scale but are another system to run
- Metadata filtering + vector search needs careful index design
- Embedding drift: re-index when you change the embedding model

## Implementation in my projects

- [ ] Accel ERP
- [ ] Pertamina Dashboard
- [ ] rf-board
- [ ] Not yet implemented

## Related

- [RAG](./rag.md)
- [Database types](../data/database-types.md)

## References

- Johnson, Douze, Jégou, "Billion-scale similarity search with GPUs" (FAISS)
