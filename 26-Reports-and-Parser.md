# Reports and the parser

`reports` owns the filing index, sec-parser semantics, notes and table grids. It
turns filing HTML into stable sections, notes and table grids — and reports its
own coverage so the model can surface degradation instead of inventing content.

## Pipeline

```
symbol + form (or accession)
  → filings_index lookup (submissions JSON, 12 h)
  → artifact already built?  → load gzip
  → GET source_url        (edgartools filing.html() fallback)
  → cap at VW_MAX_HTML_MB
  → secparser_source.parse_html(html)      → elements, warnings
  → sections.build_sections(elements, form) → sections, coverage
  → tables.extract_grid(html) per TableElement
  → persist semantic JSON + manifest row
```

`sources/edgar_source.py` owns discovery and download; `sources/secparser_source.py`
owns parsing; `domain/` owns rules. No domain module performs I/O.

## Why the submissions JSON for the index

`Company.get_filings()` materialised every historical filing and took ~480 s on a
cold cache. One `GET …/submissions/CIK##########.json` returns the full recent
history in well under a second and is cached twice (12 h in-process, 12 h in
SQLite). edgartools is still used for `Company(symbol)` and as an HTML fallback.
Both paths require the configured User-Agent.

## sec-parser constraints

Verified against **sec-parser 0.58.1** on real AAPL filings.

| Constraint | Consequence in code |
|:---|:---|
| A 10-K yields only 8 `TopSectionTitle` nodes; Items 1A, 7, 7A, 8 and 9+ are rejected as `InvalidTopSectionIn10Q` | mandatory canonical-item heuristic over `TitleElement`s |
| A 10-Q is fully classified | heuristic only fills gaps |
| Notes are level 0 in a 10-K and level 2 in a 10-Q | detect by heading text (`Note N`), never by level |
| `TableElement.table_to_markdown()` loses `colspan`, omits the GFM delimiter row and **mutates the parse tree** | never call it; read `html_tag.get_source_code()` first |
| The tree must not be rendered or rebuilt after tables are read | table HTML is captured before any other access |
| `loguru` writes to stdout by default | parser logging is redirected to stderr |

`parse_html()` returns `([{type, level, text, section_type, table_html}], warnings)`.
Elements with neither text nor table HTML are dropped. `PARSER_VERSION = "0.58.1"`
and a mismatch invalidates every artifact.

## Section IDs

IDs are derived from headings, lowercased, and stable for a filing:

| Source | Pattern | Example |
|:---|:---|:---|
| parser `TopSectionTitle` | `part{n}-item{id}` | `part2-item8` |
| heuristic `Item N` | `{part_key}-item{id}` | `part2-item7a` |
| notes | `note-{number}` | `note-8` |
| part header | `part{n}` | `part2` |

`part_key` is always `part1`…`part4` (never a bare `"1"`).

## The 10-K item heuristic

```
walk elements in document order
  PART n heading        → current_part = f"part{n}"
  "Item X — Title"      → record section, mark item seen
  "Note N" inside Item 8→ record note section
  first heading after a section → closes it
```

Coverage compares recorded IDs with the canonical set:

| Part | Expected items |
|:---|:---|
| Part I | 1, 1A, 1B, 2, 3, 4, 5 |
| Part II | 5, 6, 7, 7A, 8, 9, 9A, 9B, 9C |
| Part III | 10, 11, 12, 13, 14 |
| Part IV | 15, 16 |

Total: 23 expected IDs for a complete 10-K. The local AAPL FY2025 10-K produces
23 items, 13 notes and `degraded: false`.

## Coverage

`coverage` is the parser's self-report; the model is instructed to surface it.

| Key | Meaning |
|:---|:---|
| `parser_top_sections` | sections sec-parser classified natively |
| `heuristic_items` | items recovered by the heuristic |
| `expected_items` | canonical count for this form |
| `missing_items` | expected IDs not found |
| `notes_found` | note headings detected |
| `table_count` | extracted tables |
| `degraded` | `true` when expected items are missing, or a semantic form has zero notes |

```python
missing = [item for item in expected_ids if item not in accepted]
degraded = bool(expected_ids) and bool(missing)
if profile in SEMANTIC_FORMS and notes == 0:
    degraded = True
```

Generic forms (`8-K`, `20-F`, `40-F`, proxies) have no expected set, so
`degraded` stays `false`.

## Tables

`domain/tables.py` builds a real grid from the captured HTML:

1. Parse with BeautifulSoup (`lxml`).
2. Read every `tr` and its direct `th`/`td` children.
3. Apply `colspan`/`rowspan` into a sparse map keyed by `(row, col)`.
4. Fill covered cells with `""` so the grid stays rectangular.
5. Collapse whitespace; escape `|` so markdown cannot break.
6. Render GFM with an explicit delimiter row.

Caps: 5 000 cells, 60 columns, 500 characters per cell. Empty grids are skipped
(that is why a live 10-K can show 45 tables where an offline copy shows 47 — the
difference is empty layout tables, not lost data).

## Profiles

| Form | Profile | Expected items |
|:---|:---|:---|
| `10-K`, `10-K/A` | `10-K` | yes |
| `10-Q`, `10-Q/A` | `10-Q` | yes |
| `8-K`, `8-K/A` | `8-K` | no |
| `20-F`, `40-F` | `generic` | no |
| `DEF 14A`, … | `proxy` | no |

`is_semantic_form()` is true only for `10-K` and `10-Q`.

## Artifact lifecycle

```
artifact(symbol, accession, form)
  → in-process LRU (VW_ARTIFACT_LRU, default 2)
  → artifact_store.load(): manifest row + both files + version match
  → build_lock(cik, accession) with flock
       → re-check
       → parse and persist
```

- `save_artifact()` writes gzip atomically (temp file + rename).
- `record()` upserts the manifest; `mark_failed()` stores `status='failed'`.
- `_valid()` requires `schema_version`, `rules_version`, `parser_version`, both
  files and `status='ready'`.
- Concurrent callers for the same accession either wait for the lock or receive
  `parser_failed("artifact build already in progress; retry shortly")`.

## Limits and performance

| Item | Value |
|:---|:---|
| HTML cap | `VW_MAX_HTML_MB` (40) |
| Parse time | ~0.2–0.5 s for a 1.5 MB 10-K |
| Artifact size | 50–250 KB gzip |
| Section page | 8 000 chars default, max 12 000 |
| Table page | 40 rows default, max 100 |
| Search query | 2–120 chars, 50 hits max |

Search before reading. Paging a 40 k-character Item 7 to locate one paragraph
wastes the byte budget and the user's patience.

Tools: `filing_list` · `report_sections` · `report_section` · `report_search` ·
`report_table`. See [[21-Tools-Reference]] and [[23-Research-Workflows]]
(workflow 3).
