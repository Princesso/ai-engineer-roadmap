# Stage 08 · Retrieval-Augmented Generation and Vector Databases

> **Phase:** Building with LLMs · **Time:** 3-4 weeks (40-60 h) · **Prerequisites:** Stages 05-07.

[⬅ Back to the roadmap](../README.md)

RAG grounds a model in your own data so it can answer with current, private, citable information. Good RAG is mostly a search problem: ingestion, chunking, embeddings, hybrid retrieval, reranking and, above all, evaluation of what was retrieved.

## 🎯 Goals

By the end of this stage you should be able to:

- Build an ingestion pipeline: loading, cleaning, chunking and embedding documents
- Store and query vectors with metadata filters, and combine them with keyword search
- Improve retrieval with reranking, query rewriting and contextual chunking
- Evaluate retrieval and answers separately and cite sources in responses

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Embeddings** | embedding models, dimensions, similarity metrics, choosing models with MTEB |
| **Chunking** | fixed, recursive, semantic and document-structure-aware chunking; overlap |
| **Vector stores** | HNSW and approximate search, pgvector, Qdrant, Chroma, metadata filtering |
| **Retrieval quality** | BM25 and hybrid search, reranking, query rewriting, contextual retrieval |
| **Advanced patterns** | agentic RAG, GraphRAG, multimodal RAG, when long context replaces RAG |
| **Evaluation** | recall@k, MRR, faithfulness, answer relevance, golden datasets |
