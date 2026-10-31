# valuebot on ChatGPT (Desktop and web)

ChatGPT **cannot launch a local process**. Its connectors reach an MCP server only
over a **public HTTPS URL**, so there is no `command` / `args` block. You must run
valuebot as an **HTTP server** and give ChatGPT its public address. The same
server that speaks stdio can speak **Streamable HTTP** on request, with no new
files or dependencies.

## Verification status

| Layer | Status |
|:---|:---|
| Streamable HTTP transport in `mcp/server.py` | ✅ Verified 2026-10-31 — `initialize`, `tools/list` (19 tools), `tools/call ping` over HTTP |
| stdio behaviour unchanged | ✅ Verified — `tests/contract` 34 passed, 2 skipped |
| End-to-end ChatGPT connector | ⚠️ UNVERIFIED — requires a ChatGPT account, a public tunnel and the connector UI |

## How it works

```
ChatGPT (cloud) → HTTPS → Tunnel (ngrok / cloudflared) → valuebot Streamable HTTP → PLUGIN_DATA
```

1. **The tunnel is mandatory.** OpenAI's servers cannot reach `localhost`.
2. **The server must be told to speak HTTP.** By default it speaks stdio.
3. **Whatever the tunnel exposes is public.** valuebot ships **no authentication**.

## Prerequisites

ChatGPT with connector / developer-mode access (paid plans). A tunnel client:
[ngrok](https://ngrok.com) or
[cloudflared](https://developers.cloudflare.com/cloudflare-one/). `uv` on `PATH`
or Python 3.11–3.13. The one-time SEC identity:

```bash
cd <PLUGIN_ROOT>/
./setup.sh example-user@gmail.com
```

## Step 1 — start the HTTP transport

| Variable | Default | Meaning |
|:---|:---|:---|
| `VW_MCP_TRANSPORT` | `stdio` | set to `streamable-http` (or `http`) to serve HTTP |
| `VW_MCP_HTTP_HOST` | `127.0.0.1` | bind address |
| `VW_MCP_HTTP_PORT` | `8848` | bind port; the MCP path is always `/mcp` |

```bash
cd <PLUGIN_ROOT>
PLUGIN_DATA=<PLUGIN_DATA> VW_MCP_TRANSPORT=streamable-http \
  VW_MCP_HTTP_PORT=8848 sh mcp/run.sh
```

stderr should show `transport: streamable-http on http://127.0.0.1:8848/mcp`. The
endpoint is `http://127.0.0.1:8848/mcp` — the `/mcp` path is not optional. Leave
the process running; stopping it removes every tool mid-conversation.

> **`VW_THESIS_ROOT` is a container path.** The default `/vw-data/theses` does not
> exist on a desktop. Export it to a real absolute folder, or leave the thesis
> module unused. Do not point it at a folder you are unwilling to expose.

## Step 2 — expose it over public HTTPS

```bash
cloudflared tunnel --url http://localhost:8848
# or: ngrok http 8848
```

Copy the `https://…` address and append `/mcp`.

### The DNS-rebinding guard will block the tunnel

The MCP SDK enables Host-header validation whenever the server binds to a
loopback address. A request with `Host: <random>.trycloudflare.com` is rejected
with `Invalid Host header` / **HTTP 421** — verified. Two fixes, both with a cost:

| Fix | Cost |
|:---|:---|
| Set `VW_MCP_HTTP_HOST=0.0.0.0` | Disables the guard, binds every interface, port reachable on your LAN. Put a firewall in front. |
| Keep `127.0.0.1` and rewrite `Host` in a proxy (`proxy_set_header Host localhost;`) | Extra moving part, but keeps the guard on and the port off the LAN. |

## Step 3 — add the connector in ChatGPT

**Settings → Connectors** (older: *Beta features*) → enable **Developer mode** →
**Create** connector: Name `valuebot`, MCP server URL the `https://…/mcp` address,
Authentication *No authentication*. Save, then enable it in a chat via the tools
control. Some builds refuse `localhost`/private URLs outright — only the public
tunnel URL is usable.

## Step 4 — verify

Ask ChatGPT: *"Use ping and tell me the module statuses."* Expect four modules
`ready`, 19 tools listed. `identity_configured: false` means the SEC identity has
not been run; data tools then return `identity_not_configured` — **the wiring is
correct**.

## Security (read this)

There is **no authentication, no TLS and no CORS** in the server. Anyone holding
the URL gets all 19 tools — including `thesis_read`, which returns your private
notes.

- Treat the tunnel URL as a **password**. Shut the tunnel down when finished
  (quick tunnels get a new URL on restart).
- Do not use a long-lived named tunnel without auth in front (e.g. Cloudflare
  Access).
- If you only want filings and ratios, leave `VW_THESIS_ROOT` unset.
- Prefer `VW_MCP_HTTP_HOST=127.0.0.1` + a proxy that rewrites `Host` over binding
  `0.0.0.0`.

## What does not carry over

| Part | Status in ChatGPT |
|:---|:---|
| The 19 MCP tools | ✅ Through the connector |
| The five `skills/` folders | ❌ No `SKILL.md` support |
| The six personas | ❌ No sub-agents; no audit gate |
| `plugin.json` / Agent Plugins | ❌ No "install from directory" flow |
