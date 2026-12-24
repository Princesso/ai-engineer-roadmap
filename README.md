# 🧭 AI Engineer Roadmap: from zero to production

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Stages](https://img.shields.io/badge/stages-15-blue.svg)](#-the-stages)
[![Resources](https://img.shields.io/badge/resources-163-blueviolet.svg)](#-the-stages)
[![Link check](https://github.com/Princesso/ai-engineer-roadmap/actions/workflows/link-check.yml/badge.svg)](https://github.com/Princesso/ai-engineer-roadmap/actions/workflows/link-check.yml)

A free, open and community-maintained learning path for becoming an **AI Engineer**: someone who builds reliable, useful products on top of foundation models.

It takes you through **15 stages**, from your first line of Python to shipping, evaluating and securing LLM applications, agents and multimodal systems in production. Every stage has clear goals, the key concepts, a hand-picked set of the best resources (163 in total, 154 of them free), hands-on projects and a checklist so you know when you are ready to move on.

> **Why another roadmap?** Most lists either drown you in hundreds of links or stop at "call an API". This one is deliberately opinionated: a small number of excellent, current resources per stage, free first, with projects that build on each other into a real portfolio, and a strong focus on the skills that matter in production: evaluation, observability, cost and security. Every link is checked automatically every week.

If this roadmap helps you, please ⭐ star it so other learners can find it.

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

## 📍 The stages

| # | Stage | Phase | Time | Resources | What you will build |
|---|---|---|---|---|---|
| 01 | 🐍 [Programming and Software Engineering Foundations](stages/01-foundations.md) | Foundations | 4-8 weeks | 13 | Notes API: a FastAPI service with CRUD endpoints, SQLite storage, tests and a Dockerfile. |
| 02 | 📐 [Maths for Machine Learning](stages/02-maths.md) | Foundations | 3-6 weeks | 8 | Implement gradient descent from scratch to fit a line, and plot the loss going down. |
| 03 | 📊 [Machine Learning Fundamentals](stages/03-ml-fundamentals.md) | Foundations | 4-6 weeks | 8 | Build a spam or support-ticket classifier, choose a metric that matches the business cost, and write up the error analysis. |
| 04 | 🧠 [Deep Learning and Neural Networks](stages/04-deep-learning.md) | Foundations | 4-8 weeks | 8 | Train an image classifier with transfer learning and publish it as a Gradio demo on Hugging Face Spaces. |
| 05 | 🔤 [LLM Fundamentals and Transformers](stages/05-llm-fundamentals.md) | Building with LLMs | 3-5 weeks | 13 | Follow 'Let's build GPT' and train a tiny transformer on a text corpus of your choice. |
| 06 | ✍️ [Prompt and Context Engineering](stages/06-prompt-engineering.md) | Building with LLMs | 1-2 weeks | 8 | Create a prompt library with versioned prompts and a small test harness that scores each version. |
| 07 | 🔌 [LLM APIs, SDKs and Structured Outputs](stages/07-apis-and-sdks.md) | Building with LLMs | 2-3 weeks | 12 | An invoice or CV parser that returns validated Pydantic objects, with retries and cost logging. |
| 08 | 📚 [Retrieval-Augmented Generation and Vector Databases](stages/08-rag.md) | Building with LLMs | 3-4 weeks | 12 | Docs assistant for an open-source project with hybrid search, reranking and a 50-question evaluation set. |
| 09 | 🤖 [Agents, Tool Use and the Model Context Protocol](stages/09-agents-and-mcp.md) | Building with LLMs | 3-4 weeks | 13 | An MCP server that exposes a real API you use (for example GitHub issues or your calendar) and use it from an MCP client. |
| 10 | 🎛️ [Fine-Tuning and Model Adaptation](stages/10-fine-tuning.md) | Production and Specialisation | 2-4 weeks | 10 | Distil a large model into a small one for a narrow task (for example classification of support tickets) and compare cost and accuracy. |
| 11 | 🧪 [Evaluation and Observability](stages/11-evaluation-and-observability.md) | Production and Specialisation | 2-3 weeks | 12 | Instrument your RAG app with Langfuse or Phoenix, review 100 traces, and fix the top three failure modes. |
| 12 | 🚀 [LLMOps: Deployment, Inference and Cost](stages/12-llmops-and-deployment.md) | Production and Specialisation | 3-4 weeks | 13 | Serve an open model with vLLM, load-test it, and report time to first token and tokens per second. |
| 13 | 🛡️ [Security, Safety and Responsible AI](stages/13-security-and-responsible-ai.md) | Production and Specialisation | 1-2 weeks | 11 | Threat-model your Stage 09 agent against the OWASP LLM Top 10 and fix the top risks. |
| 14 | 🖼️ [Multimodal AI: Vision, Audio and Generation](stages/14-multimodal.md) | Production and Specialisation | 2-4 weeks | 10 | A voice assistant that transcribes speech, answers with your RAG app and speaks back. |
| 15 | 💼 [Portfolio, Career and Interviews](stages/15-portfolio-and-career.md) | Get Hired and Keep Growing | Ongoing | 12 | Capstone: a production-grade AI product for a real user group, with RAG or agents, evals, monitoring and a cost analysis. |

## 🛤️ Choose your track

You do not have to do every stage in order. Pick the track that matches where you are today:

| Your background | Suggested route | Rough duration |
|---|---|---|
| **New to programming** | Every stage in order, 01 to 15. Do every Core project. | 9-15 months part-time |
| **Software engineer** (fast track) | Skim 01, do the essentials of 02-04 (Karpathy's Zero to Hero is enough to start), then go deep on 05-13 and finish with 15. | 4-6 months part-time |
| **Data scientist / ML engineer** | Skip 01-04, start at 05, spend extra time on 08, 09, 11 and 12. | 2-4 months part-time |
| **Just need to ship an LLM feature at work** | 05 → 06 → 07 → 08 → 11 → 13, then come back for the rest. | 4-8 weeks |

Across all stages, the estimates add up to roughly **510-850 hours** of focused study and building, plus ongoing career work. Part-time at 8-10 hours a week, that is around 9-15 months.

## 📖 How to use this roadmap

1. **Star and fork** the repository so you have your own copy to track progress in.
2. **Open the stage** that matches your track and read the goals and key concepts first, so you know what to look for.
3. **Learn from one or two resources, not all of them.** The tables are ordered with the recommended starting points first; the rest are there for depth or a different style.
4. **Build the Core project** for each stage before moving on. Projects are designed to compound: the API from Stage 01 becomes the RAG app in Stage 08, which you evaluate in Stage 11 and deploy in Stage 12.
5. **Tick the checklist** in your fork. If you cannot honestly tick an item, revisit that part.
6. **Learn in public.** Share what you build and write short notes about what surprised you. That becomes your portfolio (Stage 15).

### Resource legend

| Column | Meaning |
|---|---|
| **Type** | Course, Book, Docs, Video, Article, Paper, Interactive, Tool, Library, Repo, Guide, and so on |
| **Cost** | **Free**, **Free tier** / **Freemium** (useful without paying), **Paid (audit free)** (content free to audit, certificate paid) or **Paid** |
| **Time** | Rough time for a focused learner to get the value out of it. "Ongoing" means a reference or community you keep coming back to |

## 🎓 Free Certifications

Want something verifiable to show for your learning? The [free certifications guide](docs/free-certifications.md) lists certifications, digital badges and applied credentials that are free to earn, grouped by track and mapped to the stages. A few highlights:

| Certification / Course | Provider | Credential Type | Best for |
|---|---|---|---|
| [AI Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction) | Hugging Face | Free certificate | Stage 09: agents and tool use |
| [Model Context Protocol (MCP) Course](https://huggingface.co/learn/mcp-course/unit0/introduction) | Hugging Face | Free certificate | Stage 09: building MCP servers and clients |
| [Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning) | Kaggle Learn | Free certificate | Stage 03: machine learning fundamentals |
| [Deep Learning Fundamentals](https://cognitiveclass.ai/courses/introduction-deep-learning) | IBM Cognitive Class | Free certificate | Stage 04: deep learning and neural networks |
| [IBM SkillsBuild AI and generative AI credentials](https://skillsbuild.org/digital-credentials) | IBM SkillsBuild | Free digital badges | Stages 05 to 09: generative AI, RAG and agents |
| [Introduction to Large Language Models](https://www.skills.google/course_templates/539) | Google Skills | Free digital badge | Stage 05: LLM fundamentals |
| [Integrate MCP tools with agents in Microsoft Foundry](https://learn.microsoft.com/en-us/credentials/applied-skills/integrate-model-context-protocol-tools-with-agents-in-microsoft-foundry/) | Microsoft Applied Skills | Free applied credential | Stage 09: MCP and agents on Azure |
| [Ethics of AI](https://ethics-of-ai.mooc.fi/) | University of Helsinki | Free certificate | Stage 13: responsible AI |

Certificates help most when they sit next to projects you have built and evaluated. See [how to pair free certificates with projects](docs/free-certifications.md#-making-free-certificates-count-with-hiring-managers).

## 🤝 Contributing

This roadmap is meant to be kept alive by the community. You can help by:

- **Suggesting a resource** with the [suggest a resource](https://github.com/Princesso/ai-engineer-roadmap/issues/new?template=suggest-resource.yml) issue form.
- **Reporting a broken or outdated link** with the [broken link](https://github.com/Princesso/ai-engineer-roadmap/issues/new?template=broken-link.yml) form.
- **Opening a pull request** that improves a stage, swaps a weaker resource for a better one, or adds a project idea.
- **Translating** a stage, or sharing your finished projects in the Discussions.

Please read the [contributing guide](CONTRIBUTING.md) for the resource criteria and table format, and the [code of conduct](CODE_OF_CONDUCT.md). New to a term? See the [glossary](GLOSSARY.md).

## 🙏 Inspiration and credits

This roadmap was designed after studying some of the most popular learning paths on GitHub and the web. If you want more depth or a different angle, they are excellent:

- [mlabonne/llm-course](https://github.com/mlabonne/llm-course): roadmaps and notebooks for LLM scientists and engineers.
- [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch): a large build-it-yourself AI engineering curriculum.
- [AI Engineer roadmap on roadmap.sh](https://roadmap.sh/ai-engineer): an interactive visual roadmap.
- [AI Engineering by Chip Huyen](https://github.com/chiphuyen/aie-book): the book and its free companion resources.
- [ashishps1/learn-ai-engineering](https://github.com/ashishps1/learn-ai-engineering) and [dipakkr/awesome-ai-engineering](https://github.com/dipakkr/awesome-ai-engineering): broad curated resource lists.

All resources linked here belong to their respective authors. This repository only links to them.

## 📄 License

The content of this repository is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You are free to share and adapt it, including commercially, as long as you give appropriate credit.

## ✍️ Maintainer

Created and maintained by **Oluebube Princess Egbuna** ([@Princesso](https://github.com/Princesso)), CNCF Ambassador and senior full-stack engineer. If this roadmap helps you, please ⭐ the repository and share it with someone starting their journey.
