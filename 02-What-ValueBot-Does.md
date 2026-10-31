# What valuebot does

valuebot answers questions about **one company at a time**, from that company's
own SEC filings. It is verified end-to-end against **LibreChat 0.8.8** and
exposes **19 tools** — 3 core plus 16 domain — to the model.

## Modules

| Module | Owns | Tools |
|:---|:---|:---|
| `fundamentals` | SEC XBRL facts, company identity, annual statements, line-item vocabulary | `symbol_resolve`, `company_profile`, `facts_query`, `facts_export`, `facts_timeseries`, `statement_get` |
| `analysis` | 36 ratio/growth metrics and a simple FCFF DCF | `ratio_catalog`, `ratio_compute`, `dcf_compute` |
| `reports` | filing index, sec-parser sections, notes and table grids | `filing_list`, `report_sections`, `report_section`, `report_search`, `report_table` |
| `thesis` | read-only investment vault and annotations | `thesis_read`, `thesis_annotations` |
| `calendar`, `price_action` | reserved protocols, no tools | — |

16 domain tools plus 3 core tools (`ping`, `citation_resolve`, `citation_view`).
Each module has its own SQLite file, artifacts, migrations, configuration and
tests. No module imports another module's internals or reads another module's
tables. `analysis → fundamentals` is the only cross-module edge.

## The questions it answers

| Module | The question it answers | Example |
|:---|:---|:---|
| `fundamentals` | *What did the company report?* | revenue by fiscal year, diluted share count, total debt |
| `analysis` | *What do those numbers imply?* | ROE, revenue CAGR, free cash flow, discounted cash flow value |
| `reports` | *What did the filing actually say?* | Item 7 MD&A prose, Note 8 tables, risk factors |
| `thesis` | *What did I already write about it?* | your own research notes and annotations for that ticker |

## The full tool list

`symbol_resolve` · `company_profile` · `facts_query` · `facts_timeseries` ·
`statement_get` · `ratio_catalog` · `ratio_compute` · `dcf_compute` ·
`filing_list` · `report_sections` · `report_section` · `report_search` ·
`report_table` · `thesis_read` · `thesis_annotations` · `ping` ·
`citation_resolve` · `citation_view`

Every response is byte-capped (2–8 KB), pages with `offset`/`next_offset`, and
carries `citations[]` or an explicit no-citation note for table-only slices.

## DCF, specifically

`dcf_compute` is a simple FCFF DCF:
`FCFF = EBIT × (1 − tax) + D&A − capex − ΔNWC`. Call it without assumptions
and it derives them from annual history, labels each `user`, `derived` or
`default`, and returns the assumption table with the valuation.
`assumptions_only=true` returns the table alone. Rates are decimals
(`0.08` = 8%). WACC (9%) and terminal growth (2.5%) are policy defaults, not
market observations. The output is an intrinsic value, **not a price target**.

## What valuebot is not

- **Not a price feed.** No share price, market cap, or technical analysis;
  `price_action` is reserved and disabled.
- **Not a screener.** It works one issuer at a time.
- **Not investment advice.** DCF output is an intrinsic-value calculation from
  your assumptions, not a price target.
- **Not a web search.** Evidence comes from SEC filings and your own vault.

## Supported versions

LibreChat **0.8.8+** · Agent Plugins schema **1.0.0** · MCP SDK **2.2.0+** ·
Python **3.11–3.13** (3.12 recommended).

See [[03-How-It-Works]] for how the citation contract makes these numbers
trustworthy, and [[21-Tools-Reference]] for every argument and return field.
