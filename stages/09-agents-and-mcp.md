# Stage 09 · Agents, Tool Use and the Model Context Protocol

> **Phase:** Building with LLMs · **Time:** 3-4 weeks (40-60 h) · **Prerequisites:** Stages 07 and 08.

[⬅ Back to the roadmap](../README.md)

Agents are LLMs that use tools in a loop to reach a goal. Start with simple, predictable workflows and only add autonomy where it pays off. Learn the Model Context Protocol (MCP), the open standard for connecting models to tools and data, and design for failure, cost and human oversight.

## 🎯 Goals

By the end of this stage you should be able to:

- Implement a tool-calling agent loop from scratch before using a framework
- Choose between workflows (chains, routing, parallelisation) and autonomous agents
- Build and use MCP servers to expose tools and data to any compatible client
- Add memory, planning, guardrails, human-in-the-loop approvals and tracing

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Agent loop** | observe, think, act; ReAct; stopping conditions; error recovery |
| **Workflow patterns** | prompt chaining, routing, parallelisation, orchestrator-workers, evaluator-optimiser |
| **Tools** | tool design, schemas, permissions, sandboxed code execution, browser and computer use |
| **MCP** | servers, clients, tools, resources, prompts, transports, auth |
| **Memory and state** | short-term context, long-term memory stores, checkpoints |
| **Multi-agent systems** | handoffs, supervisors, when multiple agents help and when they hurt |
| **Frameworks** | OpenAI Agents SDK, LangGraph, Pydantic AI, smolagents, Google ADK |

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [Building effective agents (Anthropic)](https://www.anthropic.com/research/building-effective-agents) | Article | Free | 1 h | Workflows vs agents and the patterns that actually work. |
| 2 | [Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course) | Course | Free | 20 h | Certified course across smolagents, LlamaIndex and LangGraph. |
| 3 | [Model Context Protocol documentation](https://modelcontextprotocol.io/) | Docs | Free | 4 h | The open standard for connecting models to tools and data. |
| 4 | [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course) | Course | Free | 10 h | Build MCP servers and clients hands-on. |
| 5 | [AI Agents for Beginners (Microsoft)](https://github.com/microsoft/ai-agents-for-beginners) | Course | Free | 15 h | Lessons on design patterns, planning, memory and multi-agent systems. |
| 6 | [12-Factor Agents (HumanLayer)](https://github.com/humanlayer/12-factor-agents) | Guide | Free | 2 h | Principles for reliable, production-grade LLM agents. |
| 7 | [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) | Library | Free | 3 h | Lightweight agents, handoffs, guardrails and tracing. |
| 8 | [LangChain Academy: Introduction to LangGraph](https://academy.langchain.com/courses/intro-to-langgraph) | Course | Free | 6 h | Stateful, controllable agent graphs. |
| 9 | [Pydantic AI](https://pydantic.dev/docs/ai/overview/) | Library | Free | 3 h | Type-safe agent framework from the Pydantic team. |
| 10 | [smolagents](https://huggingface.co/docs/smolagents/index) | Library | Free | 2 h | Minimal code-writing agents. |
| 11 | [Agent Development Kit (Google)](https://adk.dev/) | Library | Free | 3 h | Google's open framework for multi-agent systems. |
| 12 | [LLM Powered Autonomous Agents (Lilian Weng)](https://lilianweng.github.io/posts/2023-06-23-agent/) | Article | Free | 1 h | The classic overview of planning, memory and tools. |
| 13 | [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | Paper | Free | 1.5 h | The pattern behind most tool-using agents. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | A research agent from scratch (no framework) that searches the web, reads pages and writes a cited summary. |
| **Core** | An MCP server that exposes a real API you use (for example GitHub issues or your calendar) and use it from an MCP client. |
| **Stretch** | A multi-step agent with human approval for risky actions, full tracing and an evaluation suite of 30 tasks. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] I built an agent loop without a framework
- [ ] I can explain when not to use an agent
- [ ] I have built and used an MCP server
- [ ] My agents ask for approval before irreversible actions

---

[⬅ Stage 08: Retrieval-Augmented Generation and Vector Databases](08-rag.md) · [🗺️ Roadmap](../README.md) · [Stage 10: Fine-Tuning and Model Adaptation ➡](10-fine-tuning.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
