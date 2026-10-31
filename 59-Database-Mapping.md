# 59 — Database mapping

The wider data landscape around valuebot, and the v2 storage plan. This is a
condensed version of `architecture/db-mapping.md`; the full document lives in the
repository at `architecture/db-mapping.md`.

> **Scope:** all existing data storage, cache locations, formats and access
> methods used by the ValueWaffle projects that surround `librechat-plugin`.
> Primary data root (`../db`): `/Users/rkarumugam/LocalFiles/Projects/db` —
> 1.5 GB, 6,394 files.

## Visual data landscape

```mermaid
flowchart TB
    subgraph SEC["SEC / issuer data"]
        JSOND["debug/jsonData/{ticker}/<br/>companyFacts · submissions · concept_*"]
        FILING["filing/{region}/{TICKER}/{FORM}/<br/>date_accn_doc.htm"]
        MERGED["debug/merged/{region}/{TICKER}/annual/<br/>ui_payload · toc · merged_tables.md"]
    end
    subgraph STATE["Application state"]
        WS["terminal-valuewaffle/db/state/<br/>workspace.sqlite3 · provider-cache.sqlite3"]
        WSL["ValueWaffleLite/db/state/<br/>workspace.sqlite3 · provider_cache.sqlite3"]
    end
    subgraph V1["valuebot v1 plugin data"]
        V1DB["VW_DB_ROOT<br/>/vw-data/db (read-only)"]
        V1C["VW_MCP_CACHE<br/>cache.sqlite (TTL)"]
        V1T["VW_THESIS_ROOT<br/>theses/{TICKER}/thesis.md"]
    end
    subgraph V2["valuebot v2 planned — one store per module"]
        V2F["modules/fundamentals/cache.sqlite"]
        V2FH["edgar/<br/>shared edgartools HTTP cache"]
        V2A["modules/analysis/cache.sqlite"]
        V2R["modules/reports/manifest.sqlite"]
        V2RF["modules/reports/artifacts/{cik}/<br/>semantic.json.gz · html.gz"]
        V2T["modules/thesis/index.sqlite"]
    end
    JSOND --> V1DB
    FILING --> V1DB
    MERGED --> V1DB
    V1DB --> V1C
    V1T --> V1C
    V2F --> V2A
    V2FH --> V2F
    V2R --> V2RF
    V2T --> V2R
```

**Size distribution (`../db`)**

| Directory | Size | Primary content |
|:---|---:|:---|
| `macro-dataset-sources/` | 871 MB | WVS SPSS, UCDP CSVs, SIPRI/EM-DAT XLSX |
| `cache/` | 217 MB | Macro app SQLite + one 226 MB gzip pickle |
| `filing/` | 211 MB | SEC filing HTML (US/AAPL, EU packages) |
| `directory/` | 129 MB | Listed-company reference files and parse configs |
| `debug/` | 53 MB | Company facts, submissions, merged tables, debug XLSX |
| `xbrl_eu/` | 29 MB | EU combined facts JSON |
| `leadership_debug/` | 18 MB | Per-filing leadership artefacts + secparser output |
| `leadership-debug/` | 10 MB | Merged leadership artefacts |
| `cboe/` | 1.0 MB | Put/call ratio CSVs |
| `pipeline-events/` | 124 KB | JSONL pipeline event logs |
| `insider-debug/` | 92 KB | Insider summaries |
| `value-agent/` | 24 KB | Master stock lists |
| `finra/` | 20 KB | Margin statistics XLSX |

## SEC raw JSON (`../db/debug/jsonData/`)

Layout: `debug/jsonData/{ticker}/` for `aapl`, `goog`, `msft`.

| File | Size (AAPL/GOOG/MSFT) | Format | Schema |
|:---|:---|:---|:---|
| `companyFacts_<CIK>.json` | 7.3 / 5.9 / 9.3 MB | JSON | `{cik, entityName, facts:{taxonomy:{concept:{label, description, units:{unit:[{end, val, accn, fy, fp, form, filed, frame?}]}}}}}` |
| `submissions_<CIK>.json` | 292–324 KB | JSON | 24 keys: `cik` (zero-padded string), `entityType`, `sic`, `name`, `tickers`, `filings`, … |
| `concept_<Tag>_<CIK>.json` | 4–32 KB | JSON | `{cik, taxonomy, tag, label, units:{unit:[{end,val,accn,fy,fp,form,filed,frame?}]}}` |

**Access:** valuebot v1 `facts.py` parses `companyFacts_*.json`; `discovery.py`
scans `jsonData/*/`; `filings.py` reads `submissions_*.json`. **Policy:**
read-only at runtime.

## SEC filing HTML (`../db/filing/`)

```
filing/
├── de/                                   (empty)
├── eu/or.pa/packages/<LEI>/<YYYY-MM-DD>.zip   20–38 MB each
├── ind/SAIL/                             (empty)
└── us/AAPL/
    ├── 10-K/        17 .htm (FY2009–FY2025) + "A" marker file
    ├── 10-Q/        51 .htm
    ├── DEF 14A/     5 .htm
    └── htm/         submissions JSON + AAPL_filings_database.xlsx
```

**Naming**

| Kind | Pattern | Example |
|:---|:---|:---|
| Annual/quarterly | `<PERIOD_END>_<ACCESSION>_<primary-doc>.htm` | `2025-09-27_0000320193-25-000079_aapl-20250927.htm` |
| Proxy | `<ACCESSION>_<doc-stem>.htm` | `000130817925000008_aapl4359751-def14a.htm` |
| Merged markdown | `{TICKER}_{FORM}_{PERIOD_END}_{ACCESSION}_{doc}.tables.filtered.md` | `AAPL_10-K_2024-09-28_..._aapl-20240928.tables.filtered.md` |

**Access:** v1 `filings.py` scans form directories with case/spelling tolerance;
`providers/sec.py` downloads fresh HTML in the terminal project. **Policy:**
read-only.

## Merged tables (`../db/debug/merged/`)

Only `us/AAPL/annual/` exists (no quarterly).

| File | Size | Format | Schema |
|:---|:---|:---|:---|
| `ui_payload.json` | 1.2 MB | JSON | `{tables:[287], toc:[287], meta:{3}}` |
| `toc.json` | 28 KB | JSON | `[{id:"merged-table-1", heading, table_num}]` |
| `merged_tables.md` | 5,149 lines | Markdown | Cross-filing collation header + `## Table N` + `- Caption:` + GFM table |
| `filings/*.tables.filtered.md` | ~18 files | Markdown | `# <doc> — Tables`, `## Table N`, GFM tables |

**Access:** v1 `filings.py` uses `*.tables.filtered.md` for `filing_tables`.
**Policy:** read-only. **v2:** not used; tables are re-extracted from filing HTML.

## Leadership and proxy data

Two parallel trees exist:

- `leadership-debug/{ticker}/` — 12 filings × 5 artefacts + 6 aggregates + `gfp/`
  (person views, scores, merged board/compensation, pipeline summary).
- `leadership_debug/{TICKER}/` — lowercase-underscore variant, 18 MB for AAPL;
  per-filing outputs plus `secparser/<ACCESSION>/secparser_parsed.json`. This is
  the closest existing precedent for a sec-parser artifact store.

## valuebot v2 planned storage

One store per module, mirroring [Data model](53-Data-Model.md):

| Store | Contents |
|:---|:---|
| `modules/fundamentals/cache.sqlite` | `companies`, `facts`, `cache_entries` |
| `edgar/` | shared edgartools HTTP cache |
| `modules/analysis/cache.sqlite` | `metric_results`, `catalog_snapshot` |
| `modules/reports/manifest.sqlite` | `artifacts`, `filings_index`, `cache_entries` |
| `modules/reports/artifacts/{cik}/` | `semantic.json.gz`, `html.gz`, `.lock` |
| `modules/thesis/index.sqlite` | `thesis_index`, `annotation_index` |

The v1 contract (`VW_DB_ROOT` read-only, `VW_MCP_CACHE` TTL, `VW_THESIS_ROOT`
theses) is superseded by the per-module layout above.

## Next

- [Data model](53-Data-Model.md) — the v2 schema in detail
- [Architecture](51-Architecture.md) — module ownership and isolation
- [Design docs](5A-Design-Docs.md) — the blueprints behind this plan
