# valuebot on Open WebUI

**Read this constraint first.** Open WebUI's native MCP support is **Streamable
HTTP only** — it has had no native stdio MCP transport since v0.6.31. valuebot is
a **stdio-only** MCP server. There is therefore **no way to point Open WebUI at
`mcp/run.sh` directly**: an `mcpo` bridge is **mandatory**, not an optional
convenience. Open WebUI has no native stdio config file at all.

See [[40-Platforms-Overview]] for the canonical launch contract.

## Prerequisites

Run the one-time SEC identity setup from the plugin root:

```bash
cd <PLUGIN_ROOT>/
./setup.sh example-user@gmail.com
```

Open WebUI must be **v0.6.31 or newer**, and MCP support needs **both** of:
- **`WEBUI_SECRET_KEY` set** to a stable value (otherwise integration settings do
  not persist reliably).
- **`ENABLE_TOOL_SERVERS` not set to `false`.**

## Step 1 — write the bridge config (Claude format)

`mcpo` takes a **Claude-format** stdio MCP config: a top-level `mcpServers`
object. Save it somewhere stable, e.g. `~/valuebot-mcpo.json`, and replace every
`<PLUGIN_ROOT>` / `<PLUGIN_DATA>` with absolute paths:

```json
{
  "mcpServers": {
    "vw-mcp": {
      "command": "sh",
      "args": ["<PLUGIN_ROOT>/mcp/run.sh"],
      "env": {
        "EDGAR_LOCAL_DATA_DIR": "<PLUGIN_DATA>/edgar",
        "EDGAR_RATE_LIMIT_PER_SEC": "5",
        "EDGAR_HTTP_TIMEOUT": "30",
        "VW_MAX_HTML_MB": "40",
        "VW_MAX_FACTS_COMPANIES": "100",
        "VW_ENABLE_PRICE": "0",
        "VW_ARTIFACT_HTTP_PORT": "0",
        "VW_ARTIFACT_HTTP_HOST": "127.0.0.1",
        "VW_ARTIFACT_PUBLIC_BASE_URL": "",
        "UV_PROJECT_ENVIRONMENT": "<PLUGIN_DATA>/uv-env",
        "UV_CACHE_DIR": "<PLUGIN_DATA>/uv-cache",
        "UV_PYTHON_INSTALL_DIR": "<PLUGIN_DATA>/uv-python"
      }
    }
  }
}
```

`mcpo` does not expand `${VAR}` or `~` here, so any path you set must be absolute.
The server name (`vw-mcp`) becomes the **URL path segment** in step 3 — keep it.

## Step 2 — start the bridge

```bash
uvx mcpo --config ~/valuebot-mcpo.json --port 8000
```

`mcpo` exposes each server at `http://<host>:<port>/<server-name>` — for the file
above, `http://localhost:8000/vw-mcp`. Leave this process running; stopping it
removes every tool from Open WebUI.

### Security note — bind to localhost only

`mcpo` serves the MCP server over plain HTTP with **no authentication of its own**.
Anyone who can reach the port can call the tools and read filings, theses and
cached facts. Run it on `localhost` and **do not expose or port-forward `:8000`**;
on a shared host, restrict it with a firewall rule for the loopback only.

## Step 3 — register the server in Open WebUI

1. **Admin** → **Integrations** → **External Tool Servers** → **Add**
2. **Type:** `MCP (Streamable HTTP)`
3. **URL:** `http://localhost:8000/vw-mcp` — **the path must include the server
   name**. `http://localhost:8000` alone yields a bridge that answers but exposes
   **zero tools**.
4. Save, then refresh the chat's tool list.

## Skills

**Workspace** → **Skills** → upload the five `SKILL.md` folders from
`skills/`. Copy them unchanged.

## Personas

Open WebUI has **no sub-agent concept**, so `vw-orchestrator` and the five
specialists cannot be installed as agents. Approximate a persona with **Workspace
→ Models**: create a model preset per persona, paste the instructions from
`agent-builder-exports/`, and attach the relevant tool subset and skills. Behaviour
is approximated, not enforced — no dispatch, no audit gate.

## Verify it worked

Call `ping` from a chat with the tool server enabled — four modules `ready`. Then
call any data tool; until `./setup.sh` has been run it returns
`identity_not_configured`, which means **the wiring is correct**.

## Troubleshooting

| Symptom | Cause | Fix |
|:---|:---|:---|
| Bridge responds, but zero tools | Wrong URL path — server name segment missing | Use `http://localhost:8000/vw-mcp` |
| External Tool Servers page inert / settings don't persist | `ENABLE_TOOL_SERVERS=false`, or `WEBUI_SECRET_KEY` unset | Set a stable `WEBUI_SECRET_KEY`, remove the `false` |
| Connection refused | `mcpo` not running | Restart `uvx mcpo --config ~/valuebot-mcpo.json --port 8000` |
| `mcpo` exits immediately | Unsubstituted `<PLUGIN_ROOT>` in the config | Fix the path; test `sh <PLUGIN_ROOT>/mcp/run.sh` |
