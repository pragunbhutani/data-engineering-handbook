# Data Engineering Handbook

An open-source, practical guide to building data platforms and teams: from warehouse foundations and analytics engineering to reliable pipelines and agentic systems.

## Read the handbook

1. [Core Concepts](core-concepts/readme.mdx) — the vocabulary and responsibilities of a data platform.
2. [Good Conventions](good-conventions/readme.mdx) — layers, table names, and column conventions.
3. [dbt Modeling Example](dbt-modeling-example/readme.mdx) — an e-commerce walkthrough from source data to marts.
4. [Modern Data Platforms](modern-data-platforms/readme.mdx) — architecture, ingestion, reliability, governance, and cost.
5. [Product Analytics](product-analytics/readme.mdx) — event contracts, identity, and reproducible metrics.
6. [Agentic Data Engineering](agentic-data-engineering/readme.mdx) — workflows, context, MCP tools, evaluations, and an incident-assistant design.
7. [Startup Data Story](startup-data-story/readme.mdx) — how a fictional team’s needs evolve.

## Scope and currency

The September 2026 refresh fills the original empty event-tracking chapter, expands AI/ML coverage, adds modern platform operations and agentic engineering, and corrects broken navigation and dated comparisons. The original dbt and startup walkthroughs are retained; the snapshot chapter explains the newer YAML configuration path. The external dbt example repository has not been executed or migrated as part of this refresh.

New chapters emphasize durable design choices and link to primary documentation for version-sensitive details. They are not a survey of every vendor or a claim that every external example works unchanged on every current version.

## Website development

The repository root is a Mintlify documentation site. `docs.json` defines its theme, navigation, and redirects; `index.mdx` is the introduction. Chapters are MDX files with page-title frontmatter.

Use the current [Mintlify CLI](https://www.mintlify.com/docs/cli/install) with its supported Node.js version:

```sh
npm exec --yes --package=mint -- mint dev
npm exec --yes --package=mint -- mint validate
npm exec --yes --package=mint -- mint broken-links --check-anchors --check-redirects
```

Connect this repository and its root directory to the existing Mintlify project in the Mintlify dashboard. Mintlify publishes from the configured deployment branch through its GitHub integration. Local edits alone do not publish the site.

When adding a page, use an extensionless path in `docs.json` and in site links. Keep redirects when renaming existing routes. Run validation and the link checker before submitting changes.

## Contributing

Edit the Markdown source, keep internal links valid, and include primary references for version-sensitive claims. For runnable examples, document the environment and verify the expected result. Keep synthetic data clearly labeled and never include production secrets or customer records.

Licensed under the [MIT License](LICENSE).
