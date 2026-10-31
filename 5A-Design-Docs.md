# 5A — Design docs

The `architecture/design-docs/` folder in the repository holds the blueprints
behind valuebot v2 and its multi-harness distribution. They are the source of
truth for the [Architecture](51-Architecture.md), [Module contracts](52-Module-Contracts.md)
and [Roadmap](57-Roadmap.md) pages. Links below point at the files in the repo.

## valuebot-v2

The active design for the edgartools + sec-parser plugin architecture.

| Document | Purpose | Status |
|:---|:---|:---|
| [`design.md`](https://github.com/valuewaffle/valuebot/blob/main/architecture/design-docs/valuebot-v2/design.md) | edgartools + sec-parser plugin architecture, tools, schemas, diagrams, build plan | 🚧 Proposed |
| [`db-mapping.md`](https://github.com/valuewaffle/valuebot/blob/main/architecture/design-docs/valuebot-v2/db-mapping.md) | planned v2 storage: facts mirror, artifact store, TTL cache, lifecycle | 🚧 Proposed |
| [`implementation-plan.md`](https://github.com/valuewaffle/valuebot/blob/main/architecture/design-docs/valuebot-v2/implementation-plan.md) | 25 tasks, reuse matrix, task flow, phase gates | ✅ Ready |

## citation-redesign

The artifact-first citation design: `citation_resolve` tool, validated URLs, raw
concept exports.

| Document | Purpose | Status |
|:---|:---|:---|
| [`design.md`](https://github.com/valuewaffle/valuebot/blob/main/architecture/design-docs/citation-redesign/design.md) | artifact-first citations, `citation_resolve`, validated URLs, raw-concept exports | ✅ Current |
| [`db-mapping.md`](https://github.com/valuewaffle/valuebot/blob/main/architecture/design-docs/citation-redesign/db-mapping.md) | planned storage: `fundamentals/exports/`, resolver read paths, lifecycle | ✅ Current |
| [`implementation-plan.md`](https://github.com/valuewaffle/valuebot/blob/main/architecture/design-docs/citation-redesign/implementation-plan.md) | 9 tasks, serve-from-cache resolvers, phase gates | ✅ Current |

## multi-harness

Run the same MCP server from Codex CLI, Claude Code, Copilot VS Code and DeepSeek
`dsh`; Pi Agent and Copilot Desktop documented as unsupported/unverified. Docs-only
adapters — the MCP server, skills and data stores are unchanged.

| Document | Purpose | Status |
|:---|:---|:---|
| [`design.md`](https://github.com/valuewaffle/valuebot/blob/main/architecture/design-docs/multi-harness/design.md) | run the same server across harnesses; Pi unsupported, Copilot Desktop unverified | ✅ Current |
| [`implementation-plan.md`](https://github.com/valuewaffle/valuebot/blob/main/architecture/design-docs/multi-harness/implementation-plan.md) | 10 tasks, `T1 → T2 → {T3..T7} → {T8, T9} → T10`, no new storage | ✅ Ready |

## Superseded

`architecture/design-docs/_superseded/2026-10-18/` holds earlier drafts that have
been replaced by the documents above. They are kept for historical reference only.

## Next

- [Architecture](51-Architecture.md)
- [Database mapping](59-Database-Mapping.md)
