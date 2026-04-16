# Activity Log

Append-only record of all wiki operations. Never delete or rewrite existing entries.

Each entry starts with `## [YYYY-MM-DD]` so the log is parseable:
```bash
grep "^## \[" wiki/log.md | tail -10   # last 10 operations
grep "ingest" wiki/log.md              # all ingests
```

---

## [2026-04-16] init | Wiki initialized
Structure created: raw/ (articles, papers, repos, data, assets), wiki/ (concepts, entities, sources, comparisons)
Schema written: AGENTS.md
Starter files written: wiki/index.md, wiki/log.md, wiki/overview.md
Notes: Domain/topic not yet set — run `init` with your agent and describe the topic.
