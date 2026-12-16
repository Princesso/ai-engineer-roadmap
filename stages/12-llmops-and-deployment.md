# Stage 12 · LLMOps: Deployment, Inference and Cost

> **Phase:** Production and Specialisation · **Time:** 3-4 weeks (40-60 h) · **Prerequisites:** Stages 07 and 11.

[⬅ Back to the roadmap](../README.md)

Shipping AI means meeting latency, reliability and cost targets at scale. Learn how inference works, how to serve open models, how to cache, batch and route requests, and how to run AI systems like any other production service.

## 🎯 Goals

By the end of this stage you should be able to:

- Deploy an LLM application with CI/CD, configuration, secrets and monitoring
- Serve open-weight models with vLLM or llama.cpp and reason about GPU memory
- Reduce latency and cost with caching, batching, routing, quantisation and smaller models
- Design a production architecture with gateways, fallbacks, rate limiting and feedback loops

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Inference basics** | prefill vs decode, KV cache, time to first token, throughput, batching |
| **Serving** | vLLM, llama.cpp, TGI, serverless GPUs, managed endpoints |
| **Optimisation** | quantisation, speculative decoding, prompt caching, semantic caching, model routing |
| **Cost** | token budgets, cost per request and per user, self-hosting break-even |
| **Operations** | CI/CD, feature flags for prompts and models, canary releases, incident response |
| **Platform** | AI gateways, guardrails, feedback collection, data flywheels |

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [AI Engineering book resources (chiphuyen/aie-book)](https://github.com/chiphuyen/aie-book) | Repo | Free | Ongoing | Free companion resources, case studies and summaries for the book. |
| 2 | [Building A Generative AI Platform (Chip Huyen)](https://huyenchip.com/2024/07/25/genai-platform.html) | Article | Free | 1 h | The components of a production GenAI system, step by step. |
| 3 | [vLLM documentation](https://docs.vllm.ai/) | Docs | Free | 3 h | High-throughput open-model serving with PagedAttention. |
| 4 | [llama.cpp](https://github.com/ggml-org/llama.cpp) | Tool | Free | 2 h | Run quantised models on CPUs, Macs and edge devices. |
| 5 | [Mastering LLM Techniques: Inference Optimization (NVIDIA)](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/) | Article | Free | 1 h | KV cache, batching, quantisation and parallelism explained clearly. |
| 6 | [The Ultra-Scale Playbook (Hugging Face)](https://huggingface.co/spaces/nanotron/ultrascale-playbook) | Guide | Free | 8 h | Advanced: training and parallelism on GPU clusters. |
| 7 | [Prompt caching (Anthropic docs)](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | Docs | Free | 0.5 h | One of the biggest cost and latency levers you have. |
| 8 | [Artificial Analysis](https://artificialanalysis.ai/) | Tool | Free | 0.5 h | Independent comparisons of model quality, speed and price. |
| 9 | [Made With ML (Goku Mohandas)](https://madewithml.com/) | Course | Free | 30 h | Design, develop, deploy and iterate on ML systems. |
| 10 | [MLOps Zoomcamp (DataTalks.Club)](https://github.com/DataTalksClub/mlops-zoomcamp) | Course | Free | 40 h | Experiment tracking, orchestration, deployment and monitoring. |
| 11 | [Modal documentation](https://modal.com/docs) | Docs | Free tier | 2 h | Serverless GPUs for inference, fine-tuning and batch jobs. |
| 12 | [AI Engineering (Chip Huyen)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) | Book | Paid | 30 h | The definitive book on building applications with foundation models. |
| 13 | [Designing Machine Learning Systems (Chip Huyen)](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) | Book | Paid | 25 h | Classic on data, features, deployment and monitoring. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | Deploy your RAG app to a cloud host with CI/CD, secrets management and uptime monitoring. |
| **Core** | Serve an open model with vLLM, load-test it, and report time to first token and tokens per second. |
| **Stretch** | Add a gateway with caching, fallback providers and per-user rate limits, and show the cost savings. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] I can estimate monthly cost before launching
- [ ] I know the main levers for latency and cost
- [ ] I have served an open model myself
- [ ] My deployment has monitoring, alerts and a rollback plan

---

[⬅ Stage 11: Evaluation and Observability](11-evaluation-and-observability.md) · [🗺️ Roadmap](../README.md) · [Stage 13: Security, Safety and Responsible AI ➡](13-security-and-responsible-ai.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
