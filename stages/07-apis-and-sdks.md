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

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [OpenAI API documentation](https://developers.openai.com/api/docs) | Docs | Free (API is pay-per-use) | 4 h | Responses API, tools, structured outputs, streaming. |
| 2 | [OpenAI Cookbook](https://developers.openai.com/cookbook) | Examples | Free | Ongoing | Runnable recipes for real tasks. |
| 3 | [Claude API documentation (Anthropic)](https://platform.claude.com/docs/en/home) | Docs | Free (API is pay-per-use) | 4 h | Messages API, tool use, caching and more. |
| 4 | [Claude Cookbooks (Anthropic)](https://github.com/anthropics/claude-cookbooks) | Examples | Free | Ongoing | Notebooks for tool use, RAG, vision and agents. |
| 5 | [Gemini API documentation (Google)](https://aistudio.google.com/docs) | Docs | Free tier | 3 h | Generous free tier, long context and multimodal input. |
| 6 | [Ollama](https://github.com/ollama/ollama) | Tool | Free | 1 h | Run open models locally behind an OpenAI-compatible API. |
| 7 | [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers/index) | Docs | Free tier | 1 h | One client for thousands of open models across providers. |
| 8 | [Pydantic documentation](https://pydantic.dev/docs/validation/latest/get-started/) | Docs | Free | 3 h | Validation and schemas - the backbone of structured outputs. |
| 9 | [Instructor](https://python.useinstructor.com/) | Library | Free | 2 h | Typed, validated structured outputs from any LLM. |
| 10 | [LiteLLM](https://docs.litellm.ai/) | Library | Free | 1 h | One interface and gateway for 100+ model providers. |
| 11 | [AI SDK (Vercel)](https://ai-sdk.dev/docs/introduction) | Library | Free | 3 h | The TypeScript toolkit for streaming AI apps. |
| 12 | [Gradio Quickstart](https://www.gradio.app/guides/quickstart) | Docs | Free | 1 h | Ship a demo UI for your model in minutes. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | A streaming chat CLI that works with a hosted model and a local Ollama model behind one interface. |
| **Core** | An invoice or CV parser that returns validated Pydantic objects, with retries and cost logging. |
| **Stretch** | A small web app with streaming responses, user-selectable models and a per-request cost display. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] I never hard-code API keys
- [ ] I can switch providers without rewriting my app
- [ ] My app survives timeouts and rate limits
- [ ] I get structured outputs that are validated, not just hoped for

---

[⬅ Stage 06: Prompt and Context Engineering](06-prompt-engineering.md) · [🗺️ Roadmap](../README.md) · [Stage 08: Retrieval-Augmented Generation and Vector Databases ➡](08-rag.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
