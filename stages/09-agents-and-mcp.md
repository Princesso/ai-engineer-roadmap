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
