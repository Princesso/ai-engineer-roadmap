# Stage 05 · LLM Fundamentals and Transformers

> **Phase:** Building with LLMs · **Time:** 3-5 weeks (40-70 h) · **Prerequisites:** Stage 04 (or, for the fast track, Stage 01 plus curiosity).

[⬅ Back to the roadmap](../README.md)

This stage explains what a large language model actually is: a transformer trained to predict the next token, then post-trained to follow instructions. Understanding tokens, context windows, sampling and the training pipeline will make every later decision (prompting, RAG, fine-tuning, cost) easier and less superstitious.

## 🎯 Goals

By the end of this stage you should be able to:

- Explain tokenisation, embeddings, self-attention and the transformer block
- Describe the LLM lifecycle: pre-training, supervised fine-tuning, preference tuning and reasoning/RL training
- Control generation with temperature, top-p, max tokens and stop sequences
- Compare open-weight and proprietary models on quality, cost, latency, context length and licence

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Tokens** | BPE tokenisation, vocabulary, why token counts drive cost and limits |
| **Architecture** | embeddings, positional encoding, multi-head self-attention, decoder-only transformers, KV cache |
| **Training** | pre-training data, scaling laws, SFT, RLHF/DPO, reasoning models |
| **Inference** | decoding strategies, temperature, logprobs, context windows, hallucination |
| **Model landscape** | frontier APIs vs open-weight models, model cards, licences, benchmarks and their limits |

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) | Course | Free | 25 h | Transformers, tokenizers, datasets and fine-tuning with the HF ecosystem. |
| 2 | [The Illustrated Transformer (Jay Alammar)](https://jalammar.github.io/illustrated-transformer/) | Article | Free | 1 h | The most-loved visual explanation of attention. |
| 3 | [Transformer Explainer (Georgia Tech Polo Club)](https://poloclub.github.io/transformer-explainer/) | Interactive | Free | 1 h | Run GPT-2 in your browser and watch every step. |
| 4 | [LLM Visualization (Brendan Bycroft)](https://bbycroft.net/llm) | Interactive | Free | 1 h | 3D walkthrough of a GPT's internals. |
| 5 | [Let's build GPT: from scratch, in code (Karpathy)](https://www.youtube.com/watch?v=kCc8FmEb1nY) | Video | Free | 2 h | Implement a transformer language model line by line. |
| 6 | [Deep Dive into LLMs like ChatGPT (Karpathy)](https://www.youtube.com/watch?v=7xTGNNLPyMI) | Video | Free | 3.5 h | Pretraining, post-training, RL and the psychology of LLMs. |
| 7 | [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | Paper | Free | 2 h | The paper that introduced the transformer. |
| 8 | [Tiktokenizer](https://tiktokenizer.vercel.app/) | Tool | Free | 0.5 h | See exactly how text becomes tokens. |
| 9 | [LLMs-from-scratch (Sebastian Raschka)](https://github.com/rasbt/LLMs-from-scratch) | Repo | Free | 30 h | Code for building, pretraining and fine-tuning a GPT-like model. |
| 10 | [LLM Course (Maxime Labonne)](https://github.com/mlabonne/llm-course) | Repo | Free | Ongoing | Roadmaps and Colab notebooks for LLM science and engineering. |
| 11 | [Stanford CS336: Language Modeling from Scratch](https://stanford-cs336.github.io/) | Course | Free | 100 h | Advanced: build every piece of an LLM yourself. |
| 12 | [Build a Large Language Model (From Scratch) (Raschka)](https://www.manning.com/books/build-a-large-language-model-from-scratch) | Book | Paid | 30 h | The companion book to the repo above. |
| 13 | [Hands-On Large Language Models (Alammar and Grootendorst)](https://www.oreilly.com/library/view/hands-on-large-language/9781098150952/) | Book | Paid | 25 h | Highly visual, practical tour of LLM usage and internals. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | Use Tiktokenizer and a tokenizer library to compare how three models tokenise the same text, and estimate cost. |
| **Core** | Follow 'Let's build GPT' and train a tiny transformer on a text corpus of your choice. |
| **Stretch** | Load a small open model with Hugging Face transformers and implement greedy, top-k and top-p sampling yourself. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] I can explain self-attention without hand-waving
- [ ] I know why a model can be confidently wrong
- [ ] I can estimate the token cost of a request
- [ ] I can pick a model for a task and justify the trade-offs

---

[⬅ Stage 04: Deep Learning and Neural Networks](04-deep-learning.md) · [🗺️ Roadmap](../README.md) · [Stage 06: Prompt and Context Engineering ➡](06-prompt-engineering.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
