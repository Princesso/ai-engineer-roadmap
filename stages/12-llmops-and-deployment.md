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
