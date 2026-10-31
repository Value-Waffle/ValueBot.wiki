# Why valuebot

> **Educational use only — not investment advice.** valuebot is a research and
> educational tool. It is not a financial adviser and makes no recommendations.
Nothing it produces — including any DCF value — is a price target. See the
disclaimer at the top of this page.

## The problem it solves

Most AI assistants answer financial questions from training data. That data has
a date, was not written with a specific company in mind, and cannot be checked.
When such an assistant says a company earned $94.9 billion last quarter, there
is no way to find out whether the number is right, which quarter it refers to,
or whether it was restated.

valuebot closes that gap. It sits next to the model and does the retrieval
itself: it fetches the filing, parses it, computes the figure, and hands the
model a number **with its source attached**.

```
┌──────────────┐        ┌──────────────────────────────────┐
│              │  call  │  valuebot (MCP server)            │
│  LibreChat   │───────▶│  fetch filing → parse → compute  │
│  + a model   │        │  → return value + citation       │
│              │◀───────│                                  │
└──────────────┘  text  └──────────────────────────────────┘
                                  │
                                  ▼
                        SEC EDGAR (public filings)
```

The model still writes the prose. But the numbers now come from a deterministic
tool that can point at a filing, a form type, a date, and a period.

## What a LibreChat plugin is

A plugin is **a directory on disk that LibreChat loads at startup**. Per the
[Agent Plugins documentation](https://www.librechat.ai/docs/features/agent_plugins),
a plugin can bundle skills, MCP servers, and command hooks. valuebot is a
plugin: a folder with a `plugin.json` manifest, an `mcp.json` that describes
the server to launch, the server itself, five skills, and tests.

The model calls the server's tools over
[MCP](https://www.librechat.ai/docs/features/mcp) (Model Context Protocol) — a
standard interface for exposing tools to a model. The server runs as a separate
process and speaks JSON-RPC over stdio. It is launched by the host app, not by
the model.

## How it differs from Claude's financial skills

Anthropic publishes financial skills for Claude. The two approaches are
**complementary but not equivalent** — the difference is mostly about where the
data comes from.

| | Claude's financial skills | valuebot |
|:---|:---|:---|
| **What it is** | Instruction bundles + scripts (claude-cookbooks) | A LibreChat plugin with its own MCP server, skills, and agents |
| **Where the numbers come from** | **You supply them** via market-data connectors | **The plugin fetches them** from SEC EDGAR and parses filings |
| **What you must already have** | A market-data subscription, exports, connectors, credentials | One email address — no data licence, warehouse, or connector |
| **Are the figures cited?** | Not intrinsically | Yes, by contract — every number carries accession, form, date, period |
| **Market data, prices, estimates** | Available via connected feeds | **Not available** — no price feed, market cap, or analyst estimates |
| **Where it runs** | Claude.ai, Claude Code, Anthropic API | Your own self-hosted LibreChat, against public filings |
| **Model** | Claude | **Any** tool-calling model — DeepSeek, OpenCode Zen, OpenAI, Anthropic, Qwen |

In short: **Claude's skills teach a model to analyse data you already have;
valuebot supplies the filings and proves where the numbers came from.** If you
have a licensed market-data feed, the two are complementary. If you want SEC
filing data with verifiable provenance, valuebot is the tool for it.

valuebot is also deliberately narrower. It does not replace an analyst, a data
vendor, or a research platform. It is a filing-grounded research aid.

## Who should read this wiki

| You are… | Start here |
|:---|:---|
| A **user** installing valuebot | [[10-Getting-Started]] |
| A **developer** building or extending it | [[51-Architecture]] |
| A **researcher** checking trustworthiness | [[03-How-It-Works]] (the citation contract) |
| A **contributor** | [[58-Contributing]] |

Continue to [[02-What-ValueBot-Does]] for what it actually does.
