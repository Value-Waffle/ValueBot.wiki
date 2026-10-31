# Roadmap

What valuebot is building, in which order, and what "done" means for each
release. This is the **product** view: which capabilities arrive and when. For
the internals of the two reserved modules, see [[51-Architecture]] and
[[52-Module-Contracts]].

## How the pipeline works

Every capability moves through four stages. Nothing jumps a stage.

```
candidate ──▶ scoped ──▶ building ──▶ shipped
   ▲            │            │            │
   └────────────┴────────────┴────────────┘
        deferred, with a reason recorded
```

| Stage | What it means | Who moves it |
|:---|:---|:---|
| **candidate** | A request, an observation, a gap. No design work yet. | Anyone, via Discussions or an issue |
| **scoped** | Accepted into a release window. Has a name, owner, home module, exit criterion. | Maintainer, at triage |
| **building** | Merged onto a branch, under review, tested against the invariants. | Contributor, via PR |
| **shipped** | Exit criteria met, documented, released. | Maintainer, at release |

A candidate is **deferred** — rather than dropped — when it does not fit the
current window. Deferred candidates keep their reasoning so a later window can
pick them up.

### What every candidate must clear

These are gates, not preferences.

| Gate | Why it exists |
|:---|:---|
| **A primary source, or a citable path to one** | Every number valuebot emits leaves with a citation. |
| **A home module, and no new cross-module edge** | Modules are isolated by the data they own. `analysis → fundamentals` is the only permitted edge. |
| **An own store, or a demonstrable reason not to need one** | A module that reads another's tables couples their schemas. |
| **Offline tests** | The suite runs without contacting the SEC. |
| **Documented for users, not just developers** | A tool nobody can find is a tool nobody uses. |

> **The DCF stays a DCF.** No capability may turn an intrinsic value into a
> price target, and market prices may not be mixed into a valuation by default.

> **A new tool is not a new responsibility.** Every tool also needs a skill
> that teaches the model when and how to call it, and a persona that has a use
> for it.

## Release windows

| Window | Version | Focus | Side quest |
|:---|:---|:---|:---|
| **December 2026** | 0.3.x | Skills + tool expansion — **valuation models** | Calendar events |
| **March 2027** | 0.4.x | Skills + tool expansion — **report parsing** | Price and volume skills |
| **June 2027** | 0.5.x | **News** — latest headlines, by type | Insider information |

Version numbers are intent, not a promise. A window that slips moves its
version with it.

### December 2026 — 0.3.x (valuation models)

| Capability | Description | Home |
|:---|:---|:---|
| **Multi-model DCF** | Run the same DCF under several assumption sets side by side — bear / base / bull. | `analysis` |
| **Sensitivity grid** | Present value across a WACC × terminal-growth grid, with policy defaults marked. | `analysis` |
| **Reverse DCF** | Given a value, solve for the assumption set that produces it. | `analysis` |
| **Valuation skill** | A skill teaching the model to pick a model, state assumptions first, label defaults, never emit a price target. | `skills/` |

### March 2027 — 0.4.x (report parsing)

| Capability | Description | Home |
|:---|:---|:---|
| **Note-level extraction** | Address individual notes within a statement section. | `reports` |
| **Multi-year statement tables** | Render a statement across several fiscal years side by side. | `reports` |
| **Section-crossing search** | Search across a filing and return surrounding context. | `reports` |
| **Parsing skill** | Extend `semantic-report-reading` to cover note addressing and multi-year comparison. | `skills/` |

### June 2027 — 0.5.x (news)

The first capability **not** grounded in a filing. It defines the citation model
that makes it acceptable.

| Capability | Description | Home |
|:---|:---|:---|
| **Headline retrieval** | Latest headlines for an issuer, filterable by type. | `news` (new) |
| **Headline-to-filing link** | Link a headline to a filing already in the index and cite the filing. | `news` |
| **News skill** | Attribute every headline to a publisher and timestamp; mark uncorroborated claims. | `skills/` |

> **This reverses an earlier position.** News and sentiment scraping were
> previously out of scope for lack of a primary-source citation path. Publisher
> and timestamp attribution is a weaker form of grounding than a filing, but it
> is worth having **provided** the model is told which kind of claim it is
> making. Sentiment scoring remains out of scope.

## Beyond June 2027

Not scheduled — listed so the queue shape is visible.

| Candidate | Notes |
|:---|:---|
| Comparables / multiples valuation | Blocked on price data; conflicts with one-issuer-per-call design. |
| Portfolio accounting | Different data model, different audience. |
| Streaming quotes | Cost and licensing. |
| Sentiment scoring | Remains out of scope. |
| Options analytics | Separate data domain, separate vendor. |
| Order execution, brokerage | Not a research tool; regulatory scope. |

See the [code of conduct](https://github.com/valuewaffle/valuebot/blob/main/CODE_OF_CONDUCT.md)
and [[58-Contributing]] to propose or pick up work.
