# Analysis and DCF module

`analysis` owns the 36-metric engine and a simple FCFF DCF. It depends on
`fundamentals` **only** through `line_items()`. It stores no facts of its own.

## Module shape

```
analysis/
├── domain/
│   ├── metrics.py   declarative catalog: 36 MetricDef entries
│   ├── engine.py    compute_one(series, metric_id, period) → MetricResult
│   └── dcf.py       derive → validate → project → discount → sensitivity
├── service.py       line-item fetch, cache, orchestration
└── tools/           ratio_catalog, ratio_compute, dcf_compute
```

`engine.py` is pure: it receives a `LineItemSeries` and a period, and returns a
result. It never touches SQLite or the network — which is why the metric tests
need no fixtures.

## Metric definitions

```python
@dataclass(frozen=True)
class MetricDef:
    metric_id: str
    label: str
    family: str          # profitability | liquidity | leverage | efficiency
                         # cash_quality | per_share | growth
    formula: str
    line_items: tuple[str, ...]
    unit: str             # ratio | USD | shares | days | percent
    direction: str = "contextual"
    window: int = 0
    version: int = 1
```

`FORMULA_VERSION = 1` invalidates the metric cache when bumped.

### Catalog

| Family | Metrics |
|:---|:---|
| profitability | `gross_margin`, `operating_margin`, `net_margin`, `roa`, `roe`, `roic`, `fcf_margin`, `dupont_return` |
| liquidity | `current_ratio`, `quick_ratio`, `cash_ratio`, `working_capital` |
| leverage | `debt_to_equity`, `net_debt`, `net_debt_to_ebitda`, `interest_coverage`, `equity_multiplier` |
| efficiency | `asset_turnover`, `inventory_turnover`, `receivables_turnover`, `dso`, `dio`, `dpo`, `cash_conversion_cycle`, `capex_to_revenue` |
| cash_quality | `fcf`, `fcf_per_share`, `cfo_to_net_income`, `accrual_ratio` |
| per_share | `book_value_per_share`, `revenue_per_share` |
| growth | `revenue_cagr` (window 3), `eps_cagr` (3), `fcf_cagr` (3), `equity_growth` (1), `share_dilution` (1) |

Growth metrics need history beyond the requested periods. The service fetches
`periods + window` (capped at 20), so `ratio_compute(symbol, ["revenue_cagr"],
periods=3)` requests 6 periods, computes 4 CAGR points, and returns the 3
requested. `_growth()` enforces 330–400 day spacing per window year; a missing
year fails the spacing and yields `gap`.

## Quality states

Every result carries `quality`:

| State | Set when |
|:---|:---|
| `ok` | all inputs present and the result is meaningful |
| `partial` | some components missing (value computed from the rest) |
| `gap` | insufficient history for the window, or a missing period |
| `unavailable` | a required input is absent for this issuer |
| `not_meaningful` | inputs present but the ratio has no interpretation |

Typical `not_meaningful` cases: negative equity for `roe`, zero denominator,
negative revenue for a margin. The engine sets `value=None` and a `reason`, and
never emits a number that would be misread. `display` formats the value for
humans (`31.5%`, `1.71×`, `$54.8bn`) but the numeric `value` is authoritative.

## Balance-sheet basis

| Basis | Meaning | Use |
|:---|:---|:---|
| `average` (default) | mean of the fiscal year-end balance and the prior one | flow-over-stock ratios (ROE, ROA, turnover) |
| `ending` | the fiscal year-end balance | point-in-time statements and DCF inputs |

Annual instants are restricted to the canonical fiscal year-end set; without that
filter, balance-sheet items collapse to a single annual period.

## Caching

| Aspect | Value |
|:---|:---|
| TTL | 24 h |
| Bucket | `metrics` |
| Cap | 64 MB with LRU eviction |
| Invalidated by | new facts (`facts_version`), formula change (`version`), basis |

DCF results are **not** cached: they depend on overrides and must be
reproducible.

## DCF model

```
FCFF_t   = EBIT_t × (1 − tax) + D&A_t − capex_t − ΔNWC_t
PV_t     = FCFF_t / (1 + WACC)^t
TV       = FCFF_n × (1 + g) / (WACC − g)          # gordon
TV       = EBITDA_n × exit_multiple               # exit_multiple
EV       = Σ PV_t + PV(TV)
Equity   = EV − net_debt
Per share= Equity / diluted shares
```

`net_debt = total_debt − cash`; `ΔNWC = nwc_pct_revenue × Δrevenue`.

### Assumptions

Derived in order, then overridden by the caller:

| # | Assumption | Derivation |
|:---:|:---|:---|
| 1 | `revenue_growth` | 3-year revenue CAGR, clipped to range |
| 2 | `operating_margin` | mean EBIT margin over available years |
| 3 | `tax_rate` | `income_tax / pretax_income`, mean |
| 4 | `capex_pct_revenue` | mean capex / revenue |
| 5 | `da_pct_revenue` | mean D&A / revenue |
| 6 | `nwc_pct_revenue` | Δ(current assets − current liabilities) / Δrevenue |
| 7 | `wacc` | **policy default 0.09** |
| 8 | `terminal_growth` | **policy default 0.025** |
| 9 | `shares_diluted` | latest diluted shares |
| 10 | `net_debt` | `total_debt − cash` |

Each entry carries `source` (`user`/`derived`/`default`),
`assumption_quality` (`user_input`/`company_history`/`policy_default`),
`derivation`, `periods_used` and `citation`. When any assumption is a policy
default the result includes the warning `assumptions_not_company_specific`.

### Validation

Rates are **decimals** (`0.08` = 8%). `_RANGES` is inclusive:

| Input | Min | Max |
|:---|:---:|:---:|
| `revenue_growth` | −0.10 | 0.25 |
| `operating_margin` | 0.00 | 0.60 |
| `tax_rate` | 0.00 | 0.40 |
| `capex_pct_revenue` | 0.00 | 0.30 |
| `da_pct_revenue` | 0.00 | 0.20 |
| `nwc_pct_revenue` | −0.20 | 0.50 |
| `wacc` | 0.03 | 0.30 |
| `terminal_growth` | −0.02 | 0.04 |

Additional rules: `wacc − terminal_growth ≥ 0.01`; `forecast_years` integer 3–15;
`terminal_method ∈ {gordon, exit_multiple}`; `exit_multiple` required and 3–30 for
`exit_multiple`. Violations raise `InvalidArgument`.

Tools: `ratio_catalog` · `ratio_compute` · `dcf_compute`. See
[[21-Tools-Reference]] and [[23-Research-Workflows]] (workflow 4).
