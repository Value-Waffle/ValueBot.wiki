# Fundamentals module

`fundamentals` owns SEC XBRL facts, company identity, annual statements, the
line-item vocabulary, and statement normalisation. It is the only module
`analysis` depends on.

## Public surface — `FundamentalsService`

```python
api_version = 1

def resolve(self, query: str, limit: int = 10) -> list[dict]
def profile(self, symbol: str, *, refresh: bool = False) -> dict
def facts(self, symbol: str, **kwargs) -> dict
def timeseries(self, symbol: str, concept: str, **kwargs) -> dict
def statement(self, symbol: str, statement: str, *, basis: str = "company",
              periods: int = 4, accession: str | None = None,
              currency: str = "USD") -> dict
def line_items(self, symbol: str, items: Sequence[str], *, periods: int = 5,
               annual_only: bool = True,
               balance_basis: str = "average") -> LineItemSeries
def concept_vocabulary(self) -> dict[str, tuple[str, ...]]
def close(self) -> None
```

Owns: `companies`, `facts`, the line-item vocabulary, statement normalisation,
the profile cache.

## The `LineItemSeries` contract

This is the **only** structure that crosses a module boundary (used by
`analysis`).

```python
@dataclass(frozen=True)
class LineItemSeries:
    symbol: str
    cik: int
    currency: str
    periods: tuple[str, ...]                    # period_end values, newest first
    items: dict[str, tuple[LineItemValue, ...]]
    facts_version: str                          # "<facts_synced_at>:<fact_count>"

@dataclass(frozen=True)
class LineItemValue:
    line_item: str
    label: str
    unit: str
    period_end: str
    value: float | None
    concept: str            # the XBRL concept actually used
    citation: dict | None
```

Guarantees:

| Guarantee | Detail |
|:---|:---|
| Aligned periods | every item's tuple is ordered by `periods` and contains only those period ends |
| Annual instants only | balance-sheet items are filtered to fiscal year-ends, not quarters |
| Average basis | `average` averages an instant with the prior fiscal period |
| Every value cited | `citation` is always populated for a real value |
| Stable versioning | `facts_version` changes when the issuer re-syncs |

`line_items()` returns an item as an **empty tuple** when no concept matched —
callers must treat that as `unavailable`, never as zero.

## Vocabulary

36 line items in `domain/concepts.py`, each with candidate concepts (first match
wins), `unit`, `period_type` (`duration`/`instant`) and optional `derived_from`
(used by `total_debt`). `VOCABULARY_VERSION = 1`.

| Group | Items |
|:---|:---|
| income | `revenue`, `cost_of_revenue`, `gross_profit`, `operating_expenses`, `operating_income`, `da`, `interest_expense`, `pretax_income`, `income_tax`, `net_income` |
| per share | `eps_basic`, `eps_diluted`, `shares_basic`, `shares_diluted`, `sbc` |
| current assets | `cash`, `short_term_investments`, `accounts_receivable`, `inventory`, `current_assets` |
| non-current / totals | `total_assets`, `ppe_net`, `goodwill` |
| liabilities | `accounts_payable`, `current_liabilities`, `total_liabilities`, `short_term_debt`, `long_term_debt`, `total_debt` (derived) |
| equity | `equity`, `retained_earnings` |
| cash flow | `cfo`, `capex`, `cfi`, `cff`, `dividends_paid` |

## Tools backed by this module

`symbol_resolve` · `company_profile` · `facts_query` · `facts_timeseries` ·
`statement_get` · `facts_export`

See [[21-Tools-Reference]] for the user-facing tool list and
[[52-Module-Contracts]] for the full contract rules.
