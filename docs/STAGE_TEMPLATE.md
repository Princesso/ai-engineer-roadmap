# Stage template

Use this structure when proposing a new stage or restructuring an existing one. Copy it into `stages/NN-short-name.md`.

```markdown
# Stage NN · Stage title

> **Phase:** Phase name · **Time:** X-Y weeks (A-B h) · **Prerequisites:** Stages ...

[⬅ Back to the roadmap](../README.md)

One or two paragraphs explaining why this stage matters for an AI engineer and how to approach it.

## 🎯 Goals

By the end of this stage you should be able to:

- Goal written as something the learner can do
- ...

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Area** | comma-separated concepts |

## 📚 Resources

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [Title (Author)](https://url) | Course | Free | 10 h | One sentence. |

## 🛠️ Hands-on projects

| Level | Project |
|---|---|
| **Starter** | Small, guided project |
| **Core** | The project everyone should build before moving on |
| **Stretch** | Ambitious extension, ideally portfolio-worthy |

## ✅ Checklist

- [ ] Something the learner can honestly tick off
```

## Guidelines

- **Goals** describe abilities, not topics ("Build a RAG pipeline", not "RAG").
- **Key concepts** are a map, not a lesson. Keep each row to one line.
- **Resources**: 8-15 per stage, free first, recommended starting points at the top. See [CONTRIBUTING.md](../CONTRIBUTING.md) for the criteria.
- **Projects** should build on earlier stages where possible so the learner ends up with a connected portfolio.
- **Checklist** items should be honest, testable statements.
