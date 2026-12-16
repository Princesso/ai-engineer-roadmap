# Stage 03 · Machine Learning Fundamentals

> **Phase:** Foundations · **Time:** 4-6 weeks (50-90 h) · **Prerequisites:** Stages 01 and 02.

[⬅ Back to the roadmap](../README.md)

Classic machine learning teaches the habits every AI engineer needs: splitting data properly, choosing metrics, spotting overfitting and leakage, and iterating with evidence. Many production AI systems still combine LLMs with simple classifiers, rankers and heuristics, so these tools stay useful.

## 🎯 Goals

By the end of this stage you should be able to:

- Frame a problem as supervised, unsupervised or not-an-ML-problem
- Train, validate and test models with scikit-learn without leaking data
- Choose and interpret metrics (accuracy, precision, recall, F1, ROC-AUC, RMSE)
- Diagnose underfitting and overfitting and fix them with features, regularisation or more data

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Learning types** | supervised, unsupervised, self-supervised, reinforcement learning |
| **Models** | linear and logistic regression, decision trees, random forests, gradient boosting, k-means |
| **Workflow** | train/validation/test splits, cross-validation, pipelines, feature engineering |
| **Evaluation** | confusion matrix, precision/recall trade-offs, calibration, baselines |
| **Pitfalls** | data leakage, class imbalance, distribution shift, overfitting |

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) | Course | Free | 15 h | Fast, practical and refreshed in 2024 with LLM modules. |
| 2 | [Kaggle Learn](https://www.kaggle.com/learn) | Interactive | Free | 15 h | Bite-sized notebooks: intro ML, feature engineering, validation. |
| 3 | [scikit-learn: Getting Started and User Guide](https://scikit-learn.org/stable/getting_started.html) | Docs | Free | 6 h | The classic ML toolkit; its user guide doubles as a textbook. |
| 4 | [An Introduction to Statistical Learning (with Python)](https://www.statlearning.com/) | Book | Free PDF | 40 h | Gentle, rigorous statistical learning with Python labs. |
| 5 | [Hands-On ML notebooks (ageron/handson-mlp)](https://github.com/ageron/handson-mlp) | Repo | Free | Ongoing | Free Jupyter notebooks accompanying the latest Hands-On Machine Learning edition. |
| 6 | [Rules of Machine Learning (Google)](https://developers.google.com/machine-learning/guides/rules-of-ml) | Guide | Free | 2 h | Hard-won engineering lessons for ML in production. |
| 7 | [Machine Learning Specialization (Andrew Ng)](https://www.coursera.org/specializations/machine-learning-introduction) | Course | Paid (audit free) | 60 h | The most popular ML introduction, updated with Python labs. |
| 8 | [Hands-On Machine Learning with Scikit-Learn and PyTorch (Géron)](https://www.oreilly.com/library/view/hands-on-machine-learning/9798341607972/) | Book | Paid | 60 h | Code-first bestseller covering classic ML through deep learning. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | Predict house prices or Titanic survival on Kaggle with a clean scikit-learn pipeline. |
| **Core** | Build a spam or support-ticket classifier, choose a metric that matches the business cost, and write up the error analysis. |
| **Stretch** | Serve your classifier behind your Stage 01 FastAPI service and add a simple monitoring log. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] I always compare against a simple baseline
- [ ] I can explain why my test set never touches training
- [ ] I can choose a metric for a given business problem
- [ ] I can read a confusion matrix and decide what to fix next

---

[⬅ Stage 02: Maths for Machine Learning](02-maths.md) · [🗺️ Roadmap](../README.md) · [Stage 04: Deep Learning and Neural Networks ➡](04-deep-learning.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
