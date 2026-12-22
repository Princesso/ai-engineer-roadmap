# Contributing to the AI Engineer Roadmap

Thank you for helping keep this roadmap useful! It only stays good if people who use it point out what is missing, broken or outdated. This guide explains what we accept and how to submit it.

## Ways to contribute

| You want to... | Do this |
|---|---|
| Suggest a new resource | Open a [suggest a resource](https://github.com/Princesso/ai-engineer-roadmap/issues/new?template=suggest-resource.yml) issue, or open a pull request directly |
| Report a broken or outdated link | Open a [broken link](https://github.com/Princesso/ai-engineer-roadmap/issues/new?template=broken-link.yml) issue, or fix it in a pull request |
| Improve a stage (goals, concepts, projects, checklist) | Open a pull request with a short explanation |
| Propose a new stage or a big restructure | Open an issue first so we can discuss it before you do the work |
| Translate the roadmap | Open an issue so we can agree on the folder layout |

## What makes a good resource

The roadmap is deliberately **curated, not exhaustive**. Each stage aims for roughly 8-15 resources. A new resource should meet all of these:

1. **High quality.** It is accurate, clearly explained and widely respected (or obviously excellent). It teaches; it does not just market a product.
2. **Current.** It reflects how things are done today. For fast-moving topics (LLMs, agents, RAG, LLMOps) it should be from 2024 or later or actively maintained. Classics (for example a foundational paper or 3Blue1Brown) are welcome.
3. **Free first.** Free resources are preferred. Paid resources are welcome only when they are clearly among the best available, and must be marked as **Paid**. Use **Paid (audit free)** when the content can be audited for free.
4. **Stable and reachable.** The link loads without sign-up (unless the resource itself is a course or book), points to the canonical page, and is not a URL shortener, tracking link or affiliate link.
5. **Fits the stage.** It helps a learner reach that stage's goals. If it fits several stages, put it in the one where it is most useful.
6. **Not a duplicate.** If it covers the same ground as an existing resource, explain why it is better. **Replacing** a weaker resource is often more valuable than adding another one.

We will usually **not** accept: self-promotion without clear community recognition, paywalled blog posts, content locked behind sign-up walls, AI-generated listicles, or tools with no learning material.

## Resource format

Resources live in the **Resources** table of each file in [`stages/`](stages/). Add a row in this exact format:

```markdown
| # | [Resource title (Author or organisation)](https://canonical-url) | Type | Cost | Time | One sentence on why it is here. |
```

| Column | Allowed values |
|---|---|
| **#** | Row number. Renumber the rows below yours. |
| **Type** | Course, Book, Docs, Video, Article, Articles, Paper, Interactive, Tutorial, Tool, Library, Repo, Guide, Spec, Framework, Platform, Podcast, Newsletter, Blog, Game, Model, Reference, Examples |
| **Cost** | Free, Free PDF, Free online, Free tier, Freemium, Paid (audit free), Paid |
| **Time** | Rough time for a focused learner, for example `2 h`, `30 h` or `Ongoing` |

Keep free resources above paid ones, and keep the recommended starting resources at the top of the table.

## Pull request process

1. Fork the repository and create a branch, for example `add-rag-resource`.
2. Make your change. Keep each pull request focused on one stage or one topic.
3. Check links locally if you can (optional, CI will do it for you):

   ```bash
   # https://lychee.cli.rs
   lychee --config lychee.toml README.md stages/*.md
   ```

4. Use a [conventional commit](https://www.conventionalcommits.org/) style message, for example `docs(stage-08): add contextual retrieval article` or `fix(stage-05): update moved transformer explainer link`.
5. Open the pull request and fill in the template. The link checker runs automatically.
6. A maintainer will review it. We may suggest a different stage, a swap instead of an addition, or a shorter description.

## Editing a stage

Every stage follows the same structure (see [`docs/STAGE_TEMPLATE.md`](docs/STAGE_TEMPLATE.md)): goals, key concepts, resources, hands-on projects and a checklist. Keep this structure so learners always know where to look. If you change a stage's title or file name, update the stage table and journey diagram in the README too.

## Link checking

A GitHub Actions workflow ([`.github/workflows/link-check.yml`](.github/workflows/link-check.yml)) checks every link on each pull request and once a week. If the weekly run finds a broken link it opens an issue, which is a great first contribution to pick up.

Some sites (for example O'Reilly, DeepLearning.AI, LangChain Academy and OWASP GenAI) block automated checkers even though the pages work in a browser. Those domains are listed in [`lychee.toml`](lychee.toml); please check them by hand.

## Code of conduct

By participating you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md). Be kind, assume good intent, and remember that everyone here was a beginner once.

## License

By contributing you agree that your contributions are licensed under the repository's [CC BY 4.0](LICENSE) license.
