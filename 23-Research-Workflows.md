# Research workflows

Proven sequences for common research tasks. Each names the tools the model should
reach for and what a good answer looks like.

## Ground rules

1. **Resolve first.** Unknown ticker → `symbol_resolve`, never guess.
2. **Facts before prose.** Numbers come from tools, then the narrative.
3. **Every number has a citation.** A claim without one is dropped, not softened.
4. **Quality states are part of the answer.** `gap`, `unavailable` and
   `not_meaningful` are reported, not estimated around.
5. **Two fruitless calls is a stop.** If two attempts return nothing useful, say
   what is missing.

## 1. Quick company screen (3–5 calls)

> Screen AAPL on profitability, leverage and growth for the last four fiscal
> years. Cite every number and flag anything not `ok`.

```
company_profile      identity, fiscal year end, data availability
ratio_compute        roe, net_margin, operating_margin,
                     net_debt_to_ebitda, revenue_cagr, fcf_margin
facts_timeseries     only for a series the ratios do not expose
```

**Good answer:** a compact table of values by fiscal year, each row carrying an
accession, plus one short paragraph on direction and one on quality states.

## 2. Earnings-quality review

> Is Apple's reported earnings backed by cash? Compare net income, operating
> cash flow and accruals for four years.

```
ratio_compute       cfo_to_net_income, accrual_ratio, fcf, fcf_margin
statement_get       cashflow (basis: company, periods: 4)
facts_query         NetIncomeLoss, NetCashProvidedByUsedInOperatingActivities
```

**Watch for:** a `gap` in `accrual_ratio` usually means total assets for an older
period is missing — check `facts_timeseries` before declaring a conclusion.

## 3. Filing deep dive

> What did Apple say about Services margin in the latest 10-K? Quote the passage
> and show any related table.

```
filing_list          forms: ["10-K"], limit: 3
report_sections      accession, include_tables: true
report_search        query: "Services gross margin"
report_section       the section_id returned above
report_table         the table_id returned above
```

**Watch for:** `coverage.degraded: true`. It means expected items or notes were
not located; say so and, if needed, search for the passage instead of asserting
absence. **Cost tip:** `report_search` first.

## 4. DCF valuation, assumptions first

> Value AAPL with a simple DCF. Show your assumptions before the result and tell
> me which ones are policy defaults.

```
dcf_compute    assumptions_only: true          → assumption table
   (present it, ask the user to confirm or override)
dcf_compute    with confirmed overrides        → valuation + sensitivity
```

**Good answer:** (1) the assumption table with `value`, `source`
(`user`/`derived`/`default`) and `assumption_quality`; (2) an explicit statement
that WACC (9%) and terminal growth (2.5%) are policy defaults, not market
observations; (3) valuation: enterprise value, net debt, equity value, value per
share; (4) sensitivity across WACC and growth; (5) the sentence "this is
intrinsic value under these assumptions, not a price target."

**Watch for:** a model that skips straight to a share price. That violates the
`dcf-valuation` skill; re-ask with "assumptions only first".

## 5. Thesis test

> Read my AAPL thesis, list its claims, and test each one against the data.

```
thesis_read           front matter, body, attachments
ratio_compute         the metrics each claim depends on
dcf_compute           assumptions_only: true  (if a claim implies value)
report_section        the filing passage behind any qualitative claim
```

**Watch for:** an empty vault is normal. `thesis_read` returns `ok: true` with
`has_thesis: false`; ask the user for their notes instead of inventing them.

## 6. Citation audit

Run this before publishing anything.

> Audit the previous answer: does every number resolve to a tool citation? List
> any claim without one.

The auditor agent re-calls the specific tools used (`facts_query`,
`ratio_compute`, `dcf_compute`, `report_section`) and compares values.

| Failure | Fix |
|:---|:---|
| Market cap or share price quoted | out of scope — no price data exists |
| A ratio shown as a number although `quality != "ok"` | quote the state instead |
| DCF assumption with no `source` | re-run and show the table |
| Filing quote with no accession or section | re-read with `report_section` |

## 7. Comparing two companies

valuebot is single-issuer per call, so compare by running the same tool twice.

> Compare AAPL and MSFT on gross margin, operating margin, ROE and revenue CAGR
> for the last three fiscal years.

**Watch for:** different fiscal year ends. Align on `period_end`, not on labels,
and say so in the answer.

## 8. When the data is not there

Some filings are missing, restated, or tagged poorly. Report the quality state
(`gap`, `unavailable`, `not_meaningful`) and the citation that proves it, then
state what would be needed to answer. Never estimate around a missing input.

See also [[22-Agents-and-Skills]] and [[21-Tools-Reference]].
