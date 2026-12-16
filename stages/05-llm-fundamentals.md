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
