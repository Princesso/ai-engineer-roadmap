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

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [Unsloth documentation](https://unsloth.ai/docs) | Docs | Free | 4 h | Fast, memory-efficient fine-tuning that runs on free Colab GPUs. |
| 2 | [TRL documentation (Hugging Face)](https://huggingface.co/docs/trl/index) | Docs | Free | 4 h | SFT, DPO, GRPO and reward modelling trainers. |
| 3 | [PEFT documentation (Hugging Face)](https://huggingface.co/docs/peft/index) | Docs | Free | 2 h | LoRA and other parameter-efficient methods. |
| 4 | [Fine-tune Llama 3.1 Ultra-Efficiently with Unsloth (Labonne)](https://huggingface.co/blog/mlabonne/sft-llama3) | Tutorial | Free | 2 h | A complete, explained SFT walkthrough. |
| 5 | [smol course (Hugging Face)](https://github.com/huggingface/smol-course) | Course | Free | 15 h | Practical alignment and fine-tuning of small models. |
| 6 | [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) | Paper | Free | 1.5 h | The idea behind most fine-tuning today. |
| 7 | [QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314) | Paper | Free | 1.5 h | Fine-tune large models on a single GPU. |
| 8 | [Axolotl documentation](https://docs.axolotl.ai/) | Docs | Free | 2 h | Config-driven fine-tuning for many architectures. |
| 9 | [Finetuning Large Language Models (DeepLearning.AI)](https://www.deeplearning.ai/courses/finetuning-large-language-models) | Course | Free | 1 h | Short intro to when and how to fine-tune. |
| 10 | [OpenAI model optimization and fine-tuning guide](https://developers.openai.com/api/docs/guides/model-optimization) | Docs | Free (training is paid) | 1 h | Hosted SFT, DPO and reinforcement fine-tuning. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.
