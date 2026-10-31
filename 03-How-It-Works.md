# How it works

valuebot is one stdio MCP server plus five skills. The host app (LibreChat or
another harness) launches the server as a separate process; the model calls its
tools over JSON-RPC. Nothing about the tools, skills, or data changes between
harnesses — only the launcher file and the transport change.

## The request lifecycle

```
host app ──spawns──▶ valuebot server (stdio / JSON-RPC)
   │                        │
   │  tool call             │  fetch filing → parse → compute
   │───────────────────────▶│
   │                        │  attach citation
   │◀───────────────────────│  value + citations
   ▼
model writes prose, numbers carry sources
```

- **Command:** `sh`
- **Args:** `<PLUGIN_ROOT>/mcp/run.sh`
- **Transport:** stdio (Streamable HTTP is available for clients that cannot
  launch a local process — see [[48-ChatGPT]]).
- **Environment:** optional tuning; every variable has a default in
  `mcp/core/config.py`.

The launcher (`mcp/run.sh`) uses `uv run --project` when `uv` is on `PATH`, and
otherwise builds a host-local venv and installs `requirements.txt`. You never
install Python packages yourself.

## The citation contract

This is the feature that separates valuebot from an assistant that simply knows
things.

Every numeric claim leaves the server carrying a **citation**: the accession
number, the form type, the filing date, and the period it covers. Tables carry
the filing URL. A value that cannot be cited is either omitted or returned with
an explicit note saying so — it is never quietly presented as fact.

That means you can always answer *"where did that number come from?"*, and you
can go read it yourself.

```json
{
  "ok": true,
  "data": { "revenue": 394328000000 },
  "citations": [
    { "accession": "0000320193-25-000079", "form": "10-K",
      "filed": "2025-11-01", "period": "2025-09-27", "url": "https://…" }
  ]
}
```

## Data sources and their rules

valuebot reads **public SEC filings**. It does not redistribute them and does
not let you request arbitrary URLs — every tool addresses SEC endpoints by
issuer.

### SEC EDGAR

The SEC asks every automated client to identify itself and stay within a rate
limit. valuebot's compliance:

| Requirement | How valuebot meets it |
|:---|:---|
| Declare a User-Agent with a contact address | One-time setup writes `identity.json`; every request carries `User-Agent: valuebot <email>` |
| Stay under 10 requests/second | `EDGAR_RATE_LIMIT_PER_SEC` defaults to `5` — deliberately under the cap |
| Identify yourself, do not crawl | Fetches a defined set of SEC endpoints for one issuer at a time |
| Do not redistribute the data | Filings cached locally under `${PLUGIN_DATA}` for your own use; never republished |

**These obligations are yours too, as the operator.** Give it a real mailbox
and do not raise the rate limit above the SEC's cap.

### The libraries that fetch the data

| Library | License | Role | Terms |
|:---|:---|:---|:---|
| [edgartools](https://github.com/dgunning/edgartools) | MIT | Company resolution, XBRL facts, statements | Carries the SEC identity requirement |
| [sec-parser](https://github.com/alphanome-ai/sec-parser) | MIT | Parses filing HTML into semantic sections, notes, tables | Independent, no SEC affiliation; educational use only |

Both are MIT-licensed. The full dependency inventory is in
[`THIRD-PARTY-NOTICES.md`](https://github.com/valuewaffle/valuebot/blob/main/valuebot/THIRD-PARTY-NOTICES.md).

### Your thesis vault

valuebot can read a folder of **your own** research notes. It never writes to
it, and it is the only data in the system that cannot be re-downloaded. If you
put confidential material there, treat it as confidential — the plugin has no
encryption and no access control of its own.

## BYOK — bring your own key

valuebot is model-agnostic. It needs an endpoint that supports **tool calling**
and nothing else. You supply your own provider key (DeepSeek, OpenAI,
Anthropic, OpenCode Zen, …) at request time; valuebot never sees your model
credentials. See [[43-Model-Endpoints]] for provider setup.

Next: [[04-Roadmap]] for what is being built, or [[10-Getting-Started]] to
install.
