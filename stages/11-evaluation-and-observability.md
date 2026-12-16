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
