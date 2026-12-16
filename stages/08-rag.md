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

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [Contextual Retrieval (Anthropic)](https://www.anthropic.com/research/contextual-retrieval) | Article | Free | 0.5 h | Measured gains from contextual embeddings, BM25 and reranking. |
| 2 | [Retrieval-Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997) | Paper | Free | 3 h | Map of naive, advanced and modular RAG. |
| 3 | [LLM Zoomcamp (DataTalks.Club)](https://github.com/DataTalksClub/llm-zoomcamp) | Course | Free | 40 h | Build, evaluate and monitor a RAG app end to end. |
| 4 | [Pinecone Learn](https://www.pinecone.io/learn/) | Articles | Free | Ongoing | Clear explainers on embeddings, chunking, hybrid search and rerankers. |
| 5 | [Sentence Transformers documentation](https://sbert.net/) | Docs | Free | 3 h | Embeddings and rerankers you can run yourself. |
| 6 | [MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard) | Tool | Free | 0.5 h | Compare embedding models on standard benchmarks. |
| 7 | [pgvector](https://github.com/pgvector/pgvector) | Tool | Free | 2 h | Vector search inside Postgres - often all you need. |
| 8 | [Qdrant documentation](https://qdrant.tech/documentation/) | Docs | Free | 3 h | Open-source vector database with filtering and hybrid search. |
| 9 | [Chroma documentation](https://docs.trychroma.com/) | Docs | Free | 1 h | The simplest vector store for prototypes. |
| 10 | [LlamaIndex documentation](https://developers.llamaindex.ai/python/framework/) | Docs | Free | 5 h | Data connectors, indexing and query engines for RAG. |
| 11 | [Hybrid Search Explained (Weaviate)](https://weaviate.io/blog/hybrid-search-explained) | Article | Free | 0.5 h | Why combining keyword and vector search wins. |
| 12 | [Retrieval Augmented Generation (RAG) course (DeepLearning.AI)](https://www.coursera.org/learn/retrieval-augmented-generation-rag) | Course | Paid (audit free) | 20 h | Structured RAG course covering retrieval, vector DBs and evaluation. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | Chat with your own notes: a local RAG app over a folder of markdown or PDF files with source citations. |
| **Core** | Docs assistant for an open-source project with hybrid search, reranking and a 50-question evaluation set. |
| **Stretch** | Compare three chunking strategies and two embedding models, and publish a write-up with metrics. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] My RAG answers cite their sources
- [ ] I measure retrieval quality separately from answer quality
- [ ] I know when to use hybrid search and reranking
- [ ] I can explain why a given question failed

---

[⬅ Stage 07: LLM APIs, SDKs and Structured Outputs](07-apis-and-sdks.md) · [🗺️ Roadmap](../README.md) · [Stage 09: Agents, Tool Use and the Model Context Protocol ➡](09-agents-and-mcp.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
