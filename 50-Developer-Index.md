# Developer guide

Internals of valuebot v2: architecture, module contracts, storage, testing and
extension points. Read the [user guide](10-Getting-Started.md) first for what the
plugin does.

## Reading order

| # | Document | Covers |
|:---|:---|:---|
| 51 | [Architecture](51-Architecture.md) | module boundaries, dependency rules, request lifecycle, composition root |
| 52 | [Module contracts](52-Module-Contracts.md) | public surfaces, the single cross-module edge, reserved protocols |
| 53 | [Data model](53-Data-Model.md) | SQLite schemas, keys, TTLs, versioning, artifact layout |
| 54 | [Development setup](54-Development-Setup.md) | Python 3.12, venv, bootstrap, running the server by hand |
| 55 | [Testing](55-Testing.md) | every test file, fixtures, markers, how to add tests |
| 56 | [Deployment](56-Deployment.md) | manifests, loader behaviour, packaging, CI |
| 57 | [Roadmap](57-Roadmap.md) | `calendar` and `price_action` protocols |
| 58 | [Contributing](58-Contributing.md) | adding tools, metrics, modules; review checklist |
| 59 | [Database mapping](59-Database-Mapping.md) | the wider data landscape and the v2 storage plan |
| 5A | [Design docs](5A-Design-Docs.md) | links to the architecture design documents |

The [product roadmap](30-Roadmap.md) covers the whole feature pipeline, with
release windows and exit criteria.

## Quick orientation

```
valuebot/
├── plugin.json                 Agent Plugins 1.0.0 manifest
├── mcp.json                    stdio server launch + env contract
├── setup.sh                    one-time SEC User-Agent setup
├── skills/                     5 SKILL.md bundles
├── agent-builder-exports/      6 reference agent personas
├── mcp/
│   ├── server.py               composition root: build modules, register tools, ping
│   ├── core/                   config, identity, models, errors, citations, cache, envelope, response
│   └── modules/
│       ├── fundamentals/       edgartools XBRL facts and statements
│       ├── analysis/           36 metrics + FCFF DCF
│       ├── reports/            filing index + sec-parser semantics
│       ├── thesis/             read-only vault reader
│       ├── calendar/           reserved protocol, no tools
│       └── price_action/       reserved protocol, no tools
└── tests/                      unit, contract, integration
```

## Invariants

1. A module owns its data: schema, files and caches are private.
2. Cross-module access only through a documented protocol — never SQL, never a
   file path.
3. `analysis → fundamentals` is the only module-to-module edge.
4. Every numeric claim leaves the server with a citation.
5. Failures are typed; no stack trace reaches the model.
6. Responses are byte-capped and pageable; stdout is reserved for JSON-RPC.

## Where to change what

| Change | File |
|:---|:---|
| Add or change a line item | `mcp/modules/fundamentals/domain/concepts.py` |
| Add or change a metric | `mcp/modules/analysis/domain/metrics.py` + `engine.py` |
| Change DCF behaviour | `mcp/modules/analysis/domain/dcf.py` |
| Change section/note detection | `mcp/modules/reports/domain/sections.py` |
| Change table rendering | `mcp/modules/reports/domain/tables.py` |
| Change filing discovery | `mcp/modules/reports/sources/edgar_source.py` |
| Add a tool | `mcp/modules/<module>/tools/__init__.py` |
| Add configuration | `mcp/core/config.py` (+ `mcp.json`, `.env.example`, docs) |
| Add an error type | `mcp/core/errors.py` |
| Change response caps | `mcp/core/response.py` call sites |

## Other sources

- [Architecture design doc](5A-Design-Docs.md) — full design rationale
- [Database mapping](59-Database-Mapping.md) — data element → storage mapping
- [Repository README](00-Home.md) — repository overview
