# 🧭 AI Engineer Roadmap: from zero to production

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Stages](https://img.shields.io/badge/stages-15-blue.svg)](#-the-stages)
[![Resources](https://img.shields.io/badge/resources-163-blueviolet.svg)](#-the-stages)

A free, open and community-maintained learning path for becoming an **AI Engineer**: someone who builds reliable, useful products on top of foundation models.

It takes you through **15 stages**, from your first line of Python to shipping, evaluating and securing LLM applications, agents and multimodal systems in production. Every stage has clear goals, the key concepts, a hand-picked set of the best resources (163 in total, 154 of them free), hands-on projects and a checklist so you know when you are ready to move on.

> **Why another roadmap?** Most lists either drown you in hundreds of links or stop at "call an API". This one is deliberately opinionated: a small number of excellent, current resources per stage, free first, with projects that build on each other into a real portfolio, and a strong focus on the skills that matter in production: evaluation, observability, cost and security. Every link is checked automatically every week.

## 👥 Who this is for

- **Complete beginners** who want a structured path into AI engineering, starting from programming basics.
- **Software engineers** who want to move into AI engineering and need to know what to learn (and what to skip).
- **Data scientists and ML engineers** who want to go deeper on LLM applications, agents and LLMOps.
- **Mentors, bootcamps and study groups** looking for a curriculum they can fork and adapt.

## 🗺️ The journey

Four phases, fifteen stages. Open any stage from the table below.

```mermaid
flowchart TD
    subgraph P0["Foundations"]
        direction LR
        S01["01 Programming and Software Engineering Foundations"]
        S02["02 Maths for Machine Learning"]
        S03["03 Machine Learning Fundamentals"]
        S04["04 Deep Learning and Neural Networks"]
    end
    subgraph P1["Building with LLMs"]
        direction LR
        S05["05 LLM Fundamentals and Transformers"]
        S06["06 Prompt and Context Engineering"]
        S07["07 LLM APIs, SDKs and Structured Outputs"]
        S08["08 Retrieval-Augmented Generation and Vector Databases"]
        S09["09 Agents, Tool Use and the Model Context Protocol"]
    end
    subgraph P2["Production and Specialisation"]
        direction LR
        S10["10 Fine-Tuning and Model Adaptation"]
        S11["11 Evaluation and Observability"]
        S12["12 LLMOps: Deployment, Inference and Cost"]
        S13["13 Security, Safety and Responsible AI"]
        S14["14 Multimodal AI: Vision, Audio and Generation"]
    end
    subgraph P3["Get Hired and Keep Growing"]
        direction LR
        S15["15 Portfolio, Career and Interviews"]
    end
    S01 --> S02 --> S03 --> S04 --> S05 --> S06 --> S07 --> S08 --> S09 --> S10 --> S11 --> S12 --> S13 --> S14 --> S15
```
