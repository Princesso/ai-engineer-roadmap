# Stage 10 · Fine-Tuning and Model Adaptation

> **Phase:** Production and Specialisation · **Time:** 2-4 weeks (30-50 h) · **Prerequisites:** Stages 04, 05 and 11 (have an eval set before you fine-tune).

[⬅ Back to the roadmap](../README.md)

Fine-tuning changes a model's behaviour, style or format, and can make a small model as good as a large one on a narrow task. It rarely adds knowledge well (use RAG for that). Learn when to fine-tune, how to build a dataset, and how to train efficiently with LoRA/QLoRA.

## 🎯 Goals

By the end of this stage you should be able to:

- Decide between prompting, RAG and fine-tuning for a given problem
- Build, clean and format instruction and preference datasets
- Fine-tune an open model with LoRA/QLoRA on a single GPU
- Evaluate the tuned model against the base model and deploy or merge adapters

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **When to fine-tune** | format/style, latency and cost reduction, distillation, domain tone vs knowledge |
| **Data** | instruction formats, chat templates, synthetic data, deduplication, data quality over quantity |
| **Methods** | full fine-tuning, LoRA, QLoRA, SFT, DPO/ORPO, GRPO and RL fine-tuning |
| **Tooling** | Hugging Face TRL and PEFT, Unsloth, Axolotl, hosted fine-tuning APIs |
| **After training** | evaluation vs baseline, merging adapters, quantisation (GGUF), publishing to the Hub |
