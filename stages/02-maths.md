# Stage 02 · Maths for Machine Learning

> **Phase:** Foundations · **Time:** 3-6 weeks (40-80 h) · **Prerequisites:** Stage 01 (comfortable with Python and NumPy).

[⬅ Back to the roadmap](../README.md)

You do not need a maths degree to be an AI engineer, but you do need intuition. Aim to understand what vectors, gradients and probability distributions mean and to recognise them in code. Learn visually first, then practise with NumPy. Revisit this stage whenever a later concept feels like magic.

## 🎯 Goals

By the end of this stage you should be able to:

- Explain vectors, matrices, dot products and matrix multiplication, and why embeddings live in vector spaces
- Understand derivatives, the chain rule and gradients well enough to follow backpropagation
- Reason about probability, distributions, expectation and Bayes' rule
- Use descriptive statistics, sampling and hypothesis testing to judge results

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Linear algebra** | vectors, norms, dot product and cosine similarity, matrix multiplication, eigenvectors, SVD |
| **Calculus** | derivatives, partial derivatives, chain rule, gradients, gradient descent |
| **Probability** | random variables, distributions (Bernoulli, Gaussian, categorical), conditional probability, Bayes |
| **Statistics** | mean, variance, confidence intervals, A/B tests, sampling bias |
| **Information theory** | entropy, cross-entropy, KL divergence (the losses LLMs are trained on) |

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [Essence of Linear Algebra (3Blue1Brown)](https://www.3blue1brown.com/topics/linear-algebra) | Video | Free | 4 h | Builds geometric intuition for vectors, matrices and transformations. |
| 2 | [Essence of Calculus (3Blue1Brown)](https://www.3blue1brown.com/topics/calculus) | Video | Free | 3 h | Derivatives and the chain rule, visually. |
| 3 | [Mathematics for Machine Learning (Deisenroth, Faisal, Ong)](https://mml-book.github.io/) | Book | Free PDF | 40 h | The standard maths reference for ML, free from the authors. |
| 4 | [Khan Academy: Statistics and probability](https://www.khanacademy.org/math/statistics-probability) | Course | Free | 20 h | Fill probability and statistics gaps at your own pace. |
| 5 | [Seeing Theory (Brown University)](https://seeing-theory.brown.edu/) | Interactive | Free | 2 h | Beautiful interactive probability and statistics visualisations. |
| 6 | [StatQuest with Josh Starmer](https://www.youtube.com/@statquest) | Video | Free | Ongoing | Clear, short explanations of stats and ML concepts. |
| 7 | [Immersive Linear Algebra](https://immersivemath.com/ila/index.html) | Book | Free | 10 h | Linear algebra textbook with interactive figures. |
| 8 | [Mathematics for Machine Learning and Data Science (DeepLearning.AI)](https://www.coursera.org/specializations/mathematics-for-machine-learning-and-data-science) | Course | Paid (audit free) | 40 h | Structured, code-first maths with Python labs. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | Implement cosine similarity and matrix multiplication in pure Python, then compare with NumPy. |
| **Core** | Implement gradient descent from scratch to fit a line, and plot the loss going down. |
| **Stretch** | Write a notebook that explains softmax and cross-entropy with worked numerical examples. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] I can explain cosine similarity and why it is used for embeddings
- [ ] I can compute a gradient by hand for a simple function
- [ ] I understand what softmax and cross-entropy do
- [ ] I can tell whether a difference between two eval scores is likely to be noise

---

[⬅ Stage 01: Programming and Software Engineering Foundations](01-foundations.md) · [🗺️ Roadmap](../README.md) · [Stage 03: Machine Learning Fundamentals ➡](03-ml-fundamentals.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
