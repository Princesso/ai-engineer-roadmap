# Stage 04 · Deep Learning and Neural Networks

> **Phase:** Foundations · **Time:** 4-8 weeks (60-100 h) · **Prerequisites:** Stages 02 and 03.

[⬅ Back to the roadmap](../README.md)

Large language models are neural networks. Building small ones yourself removes the mystery: you will see how a loss turns into gradients, how training goes wrong, and why GPUs matter. Karpathy's Zero to Hero series is the recommended spine for this stage.

## 🎯 Goals

By the end of this stage you should be able to:

- Implement and train a small neural network with PyTorch
- Understand backpropagation, optimisers, learning rates and batching
- Recognise CNNs, RNNs and attention, and know which problems each suits
- Use GPUs (for example free Colab or Kaggle notebooks) and track experiments

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Core mechanics** | neurons, activations, loss functions, backpropagation, autograd |
| **Training** | SGD and Adam, learning-rate schedules, batch size, initialisation, normalisation, dropout |
| **Architectures** | MLPs, CNNs, RNNs/LSTMs, attention, residual connections |
| **Practice** | PyTorch tensors, Dataset/DataLoader, training loops, checkpoints, mixed precision |
| **Transfer learning** | pre-trained models, feature extraction, fine-tuning a head |

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [Neural Networks: Zero to Hero (Andrej Karpathy)](https://karpathy.ai/zero-to-hero.html) | Video | Free | 20 h | Build backprop, an MLP and GPT from scratch. The single best hands-on series. |
| 2 | [Practical Deep Learning for Coders (fast.ai)](https://course.fast.ai/) | Course | Free | 30 h | Top-down, project-first deep learning. |
| 3 | [Neural networks (3Blue1Brown)](https://www.3blue1brown.com/topics/neural-networks) | Video | Free | 3 h | Visual intuition for gradient descent, backprop and transformers. |
| 4 | [Dive into Deep Learning](https://d2l.ai/) | Book | Free | 60 h | Interactive book with runnable PyTorch code for every chapter. |
| 5 | [Understanding Deep Learning (Simon J.D. Prince)](https://udlbook.github.io/udlbook/) | Book | Free PDF | 50 h | Modern, clearly illustrated deep learning theory with notebooks. |
| 6 | [PyTorch: Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) | Docs | Free | 5 h | Official tensors-to-training-loop walkthrough. |
| 7 | [MIT 6.S191: Introduction to Deep Learning](https://introtodeeplearning.com/) | Course | Free | 15 h | Up-to-date university lectures and labs, refreshed every year. |
| 8 | [Deep Learning Specialization (DeepLearning.AI)](https://www.coursera.org/specializations/deep-learning) | Course | Paid (audit free) | 80 h | Structured classic covering CNNs, sequence models and tuning. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | Follow micrograd: build a tiny autograd engine and train an MLP on it. |
| **Core** | Train an image classifier with transfer learning and publish it as a Gradio demo on Hugging Face Spaces. |
| **Stretch** | Reproduce makemore: a character-level language model that generates names. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] I can write a PyTorch training loop from memory
- [ ] I can explain backpropagation to a friend
- [ ] I know what to try when the loss does not go down
- [ ] I have trained a model on a GPU and shared a demo

---

[⬅ Stage 03: Machine Learning Fundamentals](03-ml-fundamentals.md) · [🗺️ Roadmap](../README.md) · [Stage 05: LLM Fundamentals and Transformers ➡](05-llm-fundamentals.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
