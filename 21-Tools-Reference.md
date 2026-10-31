# Tools reference

Every valuebot capability is an MCP tool. This page documents the response
envelope, caps, citations, and the full tool list. In LibreChat the server is
named `vw-mcp`, so each tool is exposed as `<tool>_mcp_vw-mcp` (e.g.
`facts_query_mcp_vw-mcp`). You never type these names; the model calls them.

## Response envelope

Every successful call returns:

```json
{
  "ok": true,
  "module": "fundamentals",
  "tool": "facts_query",
  "symbol": "AAPL",
  "cik": 320193,
  "data": { "rows": [ "…" ], "total": 19 },
  "citations": [ { "key": "…", "label": "…", "accession": "…", "form": "10-K" } ],
  "paging": { "offset": 0, "limit": 20, "total": 19, "next_offset": null, "truncated": false },
  "meta": { "elapsed_ms": 41, "bytes": 3120 }
}
```

A failure returns a typed error — no stack trace reaches the model:

```json
{
  "ok": false,
  "error": {
    "code": "identity_not_configured",
    "message": "SEC User-Agent is not configured",
    "retryable": false,
    "hint": "Run the one-time setup: ./setup.sh your@email.com …"
  }
}
```

## Caps and paging

| Cap | Tools |
|:---|:---|
| 6 KB | `ping` (4 KB), `symbol_resolve`, `company_profile`, `facts_query`, `facts_timeseries`, `ratio_catalog`, `filing_list`, `report_sections` |
| 8 KB | `statement_get`, `facts_export`, `ratio_compute`, `dcf_compute`, `report_section`, `report_search`, `report_table`, `thesis_read`, `thesis_annotations` |
| 12 KB | `citation_resolve` |

When a payload would exceed its cap, the largest nested list is trimmed and
`"truncated": true` is added — the response is never cut mid-JSON. Prefer
`offset`/`next_offset` paging over relying on truncation.

## Citations

Citations are minted by the server, never by the model. A citation is an
**identifier, not a link** — it carries `citation_id` and **no `url`**.

| Field | Meaning |
|:---|:---|
| `key` | stable 16-char hash; identical sources deduplicate |
| `label` | human-readable description |
| `source` | `sec-xbrl`, `sec-report`, `thesis`, … |
| `accession`, `form`, `filed`, `period` | filing provenance |
| `section` | section ID for report citations |
| `citation_id` | opaque URL-safe token; pass to `citation_view` / `citation_resolve` |
| `artifact` | resolvable raw-material locator; open with `citation_resolve` |

A response carries at most 20 citations. Table-only slices still get one filing
citation.

### Citation coverage guard

Every response reports `meta.citation_coverage`:

```json
{"values": 12, "cited": 12, "dropped": 0, "ok": true}
```

A cached fact row that no citation attributes has its value **stripped** and is
marked `quality: "uncited"`. The guard fails closed, so a number computed from
the local cache can never be emitted without the citation that proves it.

### `citation_view` — inline evidence panel

```
citation_view(citation_id="eyJhY2Nlc3Npb24iOi…", offset=0, limit_chars=8000)
```

Returns the evidence as a rendered panel instead of a link: a short text summary
plus an embedded `ui://valuebot/evidence/<token>` resource that LibreChat renders
**inline** as a sandboxed panel. This is the primary evidence channel — it needs
**no browser-to-plugin network path** and works in every deployment.

### `citation_resolve`

```
citation_resolve(citation_id="eyJhY2Nlc3Npb24iOi…", offset=0, limit_chars=8000)
```

Returns the artifact as text. A malformed or incomplete token returns
`citation_unresolvable`.

### Artifact viewer (off by default)

The viewer is **off by default** (`VW_ARTIFACT_HTTP_PORT=0`). It is a debugging
convenience for an operator on the MCP host, not an evidence channel. Citations
never carry its URL. Enable only with `VW_ARTIFACT_HTTP_PORT` set and bind to
`127.0.0.1`.

## Tool list

| Module | Tool | Purpose |
|:---|:---|:---|
| core | `ping` | health check; lists module status, no SEC identity needed |
| core | `citation_resolve` | resolve a `citation_id` to text evidence |
| core | `citation_view` | resolve a `citation_id` to an inline evidence panel |
| fundamentals | `symbol_resolve` | resolve a ticker/name to CIK and issuer |
| fundamentals | `company_profile` | identity, fiscal year end, data availability |
| fundamentals | `facts_query` | XBRL facts for a concept, paged |
| fundamentals | `facts_timeseries` | a concept across periods |
| fundamentals | `statement_get` | a normalized statement (income, balance, cash flow) |
| fundamentals | `facts_export` | raw fact rows for a concept |
| analysis | `ratio_catalog` | list the 36 metrics and their families |
| analysis | `ratio_compute` | compute metrics with quality states |
| analysis | `dcf_compute` | FCFF DCF; `assumptions_only=true` returns the assumption table |
| reports | `filing_list` | filings for an issuer, newest first |
| reports | `report_sections` | semantic sections of a filing |
| reports | `report_section` | one section by ID, with tables |
| reports | `report_search` | search a filing for a passage |
| reports | `report_table` | a table grid by ID |
| thesis | `thesis_read` | read a ticker's vault document |
| thesis | `thesis_annotations` | list annotations for a ticker |

For arguments and return fields per tool, see the in-repo
`docs/users/03-tools-reference.md`. For the developer-side service contracts, see
[[24-Fundamentals]], [[25-Analysis-and-DCF]], [[26-Reports-and-Parser]],
[[27-Thesis-Vault]].
