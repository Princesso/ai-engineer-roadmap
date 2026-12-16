# Stage 01 · Programming and Software Engineering Foundations

> **Phase:** Foundations · **Time:** 4-8 weeks (60-100 h) · **Prerequisites:** None. Start here if you are new to programming.

[⬅ Back to the roadmap](../README.md)

AI engineering is software engineering first. Before touching models you need to write clean Python, use the terminal and git with confidence, test your code, and ship it as a service. Experienced developers can skim this stage and pick up only what is new to them (typically uv, FastAPI and Docker).

## 🎯 Goals

By the end of this stage you should be able to:

- Write idiomatic, typed Python 3 with functions, classes, modules and virtual environments
- Use the command line, git and GitHub day to day (branches, pull requests, rebasing, resolving conflicts)
- Write automated tests and read stack traces calmly
- Build and containerise a small HTTP API
- Load, clean and explore data with NumPy and pandas

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Python** | data structures, comprehensions, generators, type hints, async/await, packaging with uv or pip |
| **Tooling** | shell basics, environment variables, git workflows, editors, linters (ruff) and formatters |
| **Software engineering** | testing with pytest, logging, error handling, configuration and secrets, code review |
| **Web services** | HTTP, REST, JSON, FastAPI, background tasks, streaming responses |
| **Data** | NumPy arrays and broadcasting, pandas DataFrames, reading CSV/JSON/Parquet |
| **Shipping** | Docker images, docker compose, basic CI with GitHub Actions |

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [The Python Tutorial (official)](https://docs.python.org/3/tutorial/) | Docs | Free | 10 h | The canonical walkthrough of the language, straight from the source. |
| 2 | [CS50's Introduction to Programming with Python (Harvard)](https://cs50.harvard.edu/python/) | Course | Free | 30 h | Rigorous, beginner-friendly lectures with graded problem sets. |
| 3 | [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) | Book | Free online | 20 h | Practical scripting: files, web, spreadsheets. Great first projects. |
| 4 | [The Missing Semester of Your CS Education (MIT)](https://missing.csail.mit.edu/) | Course | Free | 12 h | Shell, editors, git, debugging and tooling that school never teaches. |
| 5 | [Pro Git](https://git-scm.com/book/en/v2) | Book | Free | 8 h | Everything about git, from basics to internals. |
| 6 | [GitHub Skills](https://skills.github.com/) | Interactive | Free | 4 h | Hands-on GitHub exercises inside real repositories. |
| 7 | [uv documentation](https://docs.astral.sh/uv/) | Docs | Free | 1 h | The modern, fast Python package and project manager. |
| 8 | [pytest: Get Started](https://docs.pytest.org/en/stable/getting-started.html) | Docs | Free | 2 h | Testing is what separates demos from products. |
| 9 | [FastAPI Tutorial - User Guide](https://fastapi.tiangolo.com/tutorial/) | Docs | Free | 8 h | The de facto way to serve Python AI backends. |
| 10 | [Docker: Get started](https://docs.docker.com/get-started/) | Docs | Free | 4 h | Containers are how your AI services will ship. |
| 11 | [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html) | Docs | Free | 3 h | Arrays are the language of ML. |
| 12 | [pandas: 10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html) | Docs | Free | 2 h | Tabular data wrangling, fast. |
| 13 | [Real Python](https://realpython.com/) | Tutorials | Freemium | Ongoing | Deep, well-edited tutorials on almost every Python topic. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | CLI expense tracker: a typed Python CLI that reads and writes CSV, with pytest tests. |
| **Core** | Notes API: a FastAPI service with CRUD endpoints, SQLite storage, tests and a Dockerfile. |
| **Stretch** | Add GitHub Actions CI that lints, tests and builds the image on every pull request. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] I can create a project with uv, add dependencies and run it in a virtual environment
- [ ] I use git branches and pull requests without fear
- [ ] I write tests before or alongside my code
- [ ] I can build and run a FastAPI service inside Docker
- [ ] I can explore a dataset with pandas and explain what I found

---

[🗺️ Roadmap](../README.md) · [Stage 02: Maths for Machine Learning ➡](02-maths.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
