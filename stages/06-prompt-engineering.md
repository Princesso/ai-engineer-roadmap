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

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [Prompt Engineering Guide (DAIR.AI)](https://www.promptingguide.ai/) | Guide | Free | 6 h | Comprehensive, community-maintained techniques and papers. |
| 2 | [Claude prompt engineering overview (Anthropic)](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) | Docs | Free | 3 h | Vendor guide with techniques that transfer to every model. |
| 3 | [Prompt Engineering Interactive Tutorial (Anthropic)](https://github.com/anthropics/prompt-eng-interactive-tutorial) | Interactive | Free | 5 h | Nine hands-on chapters with exercises. |
| 4 | [OpenAI prompt engineering guide](https://developers.openai.com/api/docs/guides/prompt-engineering) | Docs | Free | 2 h | Official strategies, including for reasoning models. |
| 5 | [Gemini API prompt design strategies (Google)](https://aistudio.google.com/docs/prompting-strategies) | Docs | Free | 1 h | Concise, example-driven prompting guidance. |
| 6 | [Effective context engineering for AI agents (Anthropic)](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | Article | Free | 0.5 h | Why context, not just the prompt, is what you engineer. |
| 7 | [ChatGPT Prompt Engineering for Developers (DeepLearning.AI)](https://www.deeplearning.ai/courses/chatgpt-prompt-eng) | Course | Free | 1.5 h | Short classic course on prompting through the API. |
| 8 | [Learn Prompting](https://learnprompting.org/) | Course | Freemium | 5 h | Beginner-friendly open prompting curriculum. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | Build a prompt that extracts structured fields from messy emails and test it on 20 examples. |
| **Core** | Create a prompt library with versioned prompts and a small test harness that scores each version. |
| **Stretch** | Compare zero-shot, few-shot and chained prompts on the same task and publish the results. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] My prompts have explicit instructions, examples and output formats
- [ ] I keep a set of test inputs for each important prompt
- [ ] I can explain the difference between prompt and context engineering
- [ ] I measure before and after every prompt change

---

[⬅ Stage 05: LLM Fundamentals and Transformers](05-llm-fundamentals.md) · [🗺️ Roadmap](../README.md) · [Stage 07: LLM APIs, SDKs and Structured Outputs ➡](07-apis-and-sdks.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
