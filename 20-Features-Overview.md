# Features & capabilities overview

valuebot answers financial questions from primary sources instead of prose. Every
numeric claim carries a citation to the accession, form, filing date and period
it came from. Tables carry the filing URL.

## What it does, by module

| Module | Answers | Example |
|:---|:---|:---|
| `fundamentals` | What did the company report? | revenue by fiscal year, diluted shares, total debt |
| `analysis` | What do those numbers imply? | ROE, revenue CAGR, free cash flow, DCF value |
| `reports` | What did the filing say? | Item 7 MD&A text, Note 8 tables, risk factors |
| `thesis` | What did I already write? | my thesis notes and annotations for this ticker |

## The 19 tools

`symbol_resolve` · `company_profile` · `facts_query` · `facts_timeseries` ·
`statement_get` · `ratio_catalog` · `ratio_compute` · `dcf_compute` ·
`filing_list` · `report_sections` · `report_section` · `report_search` ·
`report_table` · `thesis_read` · `thesis_annotations` · `ping` ·
`citation_resolve` · `citation_view`

Every response is byte-capped (2–8 KB), pages with `offset`/`next_offset`, and
carries `citations[]` or an explicit no-citation note for table-only slices.

## Five skills

Skills are instruction bundles the model loads when a task matches. They encode
the behaviour that makes valuebot's output trustworthy.

| Skill | Teaches the model to |
|:---|:---|
| `grounded-citation` | attach `[n]` markers to tool citations, render the references footer, drop any claim without a citation |
| `hypothesis-analysis` | structure research as hypothesis → claims → evidence → verdict |
| `ratio-analysis` | choose metrics with `ratio_catalog`, respect quality states, never present `unavailable` as a number |
| `dcf-valuation` | run the DCF assumptions-first, name policy defaults, show sensitivity, label output as intrinsic value |
| `semantic-report-reading` | navigate section IDs and notes, handle `coverage.degraded`, page tables, cite sections |

## Six reference agents

`agent-builder-exports/` holds six personas (Orchestrator, Fundamentals,
Analysis, Reports, Thesis, Citation Auditor). They are created once in Agent
Builder — see [[22-Agents-and-Skills]].

## What valuebot is not

- **Not a price feed.** No share price, market cap, or technical analysis.
- **Not a screener.** It works one issuer at a time.
- **Not investment advice.** DCF output is an intrinsic-value calculation, not a price target.
- **Not a web search.** Evidence comes from SEC filings and your own vault.

## Where to go next

- Every tool's arguments and return shape → [[21-Tools-Reference]]
- Skills and the six agents → [[22-Agents-and-Skills]]
- Proven prompt patterns → [[23-Research-Workflows]]
- Per-module internals → [[24-Fundamentals]], [[25-Analysis-and-DCF]], [[26-Reports-and-Parser]], [[27-Thesis-Vault]]
