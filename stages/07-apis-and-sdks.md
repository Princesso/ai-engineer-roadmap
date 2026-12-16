# Stage 07 · LLM APIs, SDKs and Structured Outputs

> **Phase:** Building with LLMs · **Time:** 2-3 weeks (25-40 h) · **Prerequisites:** Stages 01 and 06.

[⬅ Back to the roadmap](../README.md)

Most AI engineering happens through APIs. Learn the major providers' SDKs, local models through Ollama, streaming, structured outputs and the production basics: retries, timeouts, rate limits, cost tracking and keeping keys out of your code.

## 🎯 Goals

By the end of this stage you should be able to:

- Call proprietary and open models through their official SDKs and through a gateway
- Stream responses to a UI and handle errors, retries and rate limits
- Get validated structured output (JSON Schema, Pydantic) and use function calling
- Run models locally for privacy, offline work and cheap experiments

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Provider APIs** | chat/messages/responses APIs, roles, streaming, token usage fields |
| **Structured output** | JSON mode, JSON Schema, Pydantic models, validation and repair |
| **Function calling** | tool schemas, tool-call loops, parallel calls |
| **Reliability** | timeouts, exponential backoff, idempotency, fallbacks across providers |
| **Local models** | Ollama, llama.cpp, quantised GGUF models, OpenAI-compatible endpoints |
| **Frontends** | streaming UIs with Gradio, Streamlit or the Vercel AI SDK |
