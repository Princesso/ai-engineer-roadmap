# Stage 06 · Prompt and Context Engineering

> **Phase:** Building with LLMs · **Time:** 1-2 weeks (15-25 h) · **Prerequisites:** Stage 05.

[⬅ Back to the roadmap](../README.md)

Prompting is the cheapest, fastest lever you have, and context engineering, deciding exactly what information goes into the model's window, is what makes systems reliable. Treat prompts like code: version them, test them and measure changes.

## 🎯 Goals

By the end of this stage you should be able to:

- Write clear instructions with roles, examples, delimiters and output formats
- Use few-shot examples, step-by-step reasoning and prompt chaining appropriately
- Design the full context: system prompt, retrieved data, tool results and memory
- Version and test prompts instead of tweaking them by feel

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Techniques** | zero-shot, few-shot, chain-of-thought, self-consistency, prompt chaining |
| **Structure** | system vs user messages, XML/markdown delimiters, output schemas |
| **Context engineering** | what to include, ordering, compression, long-context trade-offs |
| **Reasoning models** | when to let the model think and when to keep prompts short |
| **Process** | prompt versioning, regression tests, A/B comparisons |
