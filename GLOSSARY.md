# Glossary

Short, plain-English definitions of terms used across the roadmap. The stage where each term is covered in depth is in brackets.

| Term | Meaning |
|---|---|
| **Agent** | An LLM that uses tools in a loop, deciding its own next step, to reach a goal. [09] |
| **Attention** | The transformer mechanism that lets each token weigh how relevant every other token is. [05] |
| **BM25** | A classic keyword-ranking algorithm, often combined with vector search. [08] |
| **Chunking** | Splitting documents into smaller pieces before embedding them for retrieval. [08] |
| **Context window** | The maximum number of tokens a model can read and write in one request. [05] |
| **Context engineering** | Deciding exactly what information (instructions, data, tool results, memory) goes into the model's context. [06] |
| **DPO** | Direct Preference Optimization: tuning a model on pairs of preferred and rejected answers without a separate reward model. [10] |
| **Embedding** | A vector of numbers that represents the meaning of text, images or audio. [08] |
| **Eval** | A repeatable test that measures how well an AI system performs on a task. [11] |
| **Fine-tuning** | Further training a pre-trained model on your own data to change its behaviour. [10] |
| **Function calling / tool use** | A model returning a structured request to call a function, which your code executes. [07, 09] |
| **Guardrails** | Checks on inputs and outputs that block or fix unsafe or invalid content. [13] |
| **Hallucination** | A confident but false or unsupported output. [05] |
| **Hybrid search** | Combining keyword search (such as BM25) with vector search. [08] |
| **Inference** | Running a trained model to produce outputs. [12] |
| **KV cache** | Stored attention keys and values that make generating each new token faster. [12] |
| **LLM-as-judge** | Using a language model to grade the outputs of another model. [11] |
| **LoRA / QLoRA** | Parameter-efficient fine-tuning that trains small low-rank adapters (QLoRA does this on a quantised model). [10] |
| **MCP** | Model Context Protocol: an open standard for connecting AI applications to tools and data sources. [09] |
| **Observability** | Tracing, logging and monitoring an AI system so you can see what it did and why. [11] |
| **Prompt injection** | An attack where untrusted text tricks a model into ignoring its instructions. [13] |
| **Quantisation** | Storing model weights with fewer bits to save memory and speed up inference. [12] |
| **RAG** | Retrieval-Augmented Generation: retrieving relevant data and adding it to the prompt so answers are grounded. [08] |
| **Reranker** | A model that re-scores retrieved results so the most relevant come first. [08] |
| **RLHF** | Reinforcement Learning from Human Feedback: aligning a model with human preferences. [05, 10] |
| **Structured output** | Model output constrained to a schema such as JSON, then validated. [07] |
| **Temperature** | A sampling setting: lower is more deterministic, higher is more varied. [05] |
| **Token** | The unit of text a model reads and writes, often part of a word. [05] |
| **Transformer** | The neural network architecture behind modern LLMs, built on self-attention. [05] |
| **Vector database** | A database optimised for storing embeddings and finding the most similar ones. [08] |
| **VLM** | Vision-language model: a model that takes images and text as input. [14] |
