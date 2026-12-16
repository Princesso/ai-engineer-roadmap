# Stage 11 · Evaluation and Observability

> **Phase:** Production and Specialisation · **Time:** 2-3 weeks (25-40 h) · **Prerequisites:** Stages 07-09.

[⬅ Back to the roadmap](../README.md)

Evals are the difference between a demo and a product. Start with error analysis on real outputs, turn what you find into tests, and trace everything in production. This is the skill that most clearly separates senior AI engineers from the rest.

## 🎯 Goals

By the end of this stage you should be able to:

- Run error analysis on real traces and turn failure modes into eval criteria
- Build eval datasets and combine code-based checks, human review and LLM-as-judge
- Run evals in CI so prompt and model changes cannot silently regress
- Trace, monitor and debug LLM apps in production with OpenTelemetry-compatible tools

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Error analysis** | reading traces, open coding of failures, prioritising by frequency and impact |
| **Eval types** | assertions, reference-based metrics, LLM-as-judge, pairwise comparisons, human evaluation |
| **Datasets** | golden sets, synthetic test generation, slices and edge cases, keeping evals fresh |
| **RAG and agent evals** | retrieval metrics, faithfulness, tool-call correctness, task success |
| **Observability** | traces and spans, latency and token metrics, user feedback, cost dashboards |
| **Benchmarks** | what public leaderboards can and cannot tell you |

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [Your AI Product Needs Evals (Hamel Husain)](https://hamel.dev/blog/posts/evals/) | Article | Free | 1 h | The essay that made evals mainstream for AI engineers. |
| 2 | [A Field Guide to Rapidly Improving AI Products (Hamel Husain)](https://hamel.dev/blog/posts/field-guide/) | Article | Free | 1 h | Error analysis first; tools second. |
| 3 | [Task-Specific LLM Evals that Do and Don't Work (Eugene Yan)](https://eugeneyan.com/writing/evals/) | Article | Free | 1 h | Which metrics are worth trusting per task. |
| 4 | [What We Learned from a Year of Building with LLMs](https://applied-llms.org/) | Guide | Free | 2 h | Tactical, operational and strategic lessons from practitioners. |
| 5 | [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) | Paper | Free | 1.5 h | Strengths and biases of model graders. |
| 6 | [promptfoo](https://www.promptfoo.dev/docs/intro/) | Tool | Free | 2 h | Test prompts, models and RAG in CI; includes red teaming. |
| 7 | [Ragas documentation](https://docs.ragas.io/) | Library | Free | 2 h | Metrics and test-set generation for RAG and agents. |
| 8 | [DeepEval](https://deepeval.com/docs/getting-started) | Library | Free | 2 h | Pytest-style unit tests for LLM outputs. |
| 9 | [Inspect (UK AI Security Institute)](https://inspect.aisi.org.uk/) | Library | Free | 3 h | Rigorous framework for evals, including agentic tasks. |
| 10 | [Langfuse documentation](https://langfuse.com/docs) | Tool | Free (self-host) / Paid cloud | 2 h | Open-source tracing, prompt management and evals. |
| 11 | [Arize Phoenix](https://arize.com/docs/phoenix) | Tool | Free | 2 h | Open-source observability built on OpenTelemetry. |
| 12 | [OpenTelemetry semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) | Spec | Free | 1 h | The emerging standard for tracing LLM calls. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | Add promptfoo or DeepEval tests to your Stage 07 app and run them in GitHub Actions. |
| **Core** | Instrument your RAG app with Langfuse or Phoenix, review 100 traces, and fix the top three failure modes. |
| **Stretch** | Build and validate an LLM-as-judge against your own human labels and report agreement. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] I look at real outputs every week
- [ ] Every important prompt has automated tests in CI
- [ ] I can trace a bad answer back to the step that caused it
- [ ] I validated my LLM judge against human labels

---

[⬅ Stage 10: Fine-Tuning and Model Adaptation](10-fine-tuning.md) · [🗺️ Roadmap](../README.md) · [Stage 12: LLMOps: Deployment, Inference and Cost ➡](12-llmops-and-deployment.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
