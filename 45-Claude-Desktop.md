# valuebot on Claude Desktop

Installs the valuebot stdio MCP server into the **Claude Desktop app**
(Anthropic). Claude Desktop is an **MCP client only** — it runs the 19 MCP tools
but does **not** load this repository's `skills/` folder or the six personas.

> **Verification status.** Verified on macOS on 2026-10-31:
> `./install.sh --harness claude-desktop` merged `mcpServers.vw-mcp` into an
> existing config without disturbing other keys, and the installed
> `sh <PLUGIN_ROOT>/mcp/run.sh` command completed a full JSON-RPC handshake — 19
> tools listed, `ping` reporting four `ready` modules. Quit and relaunch the app,
> then confirm in `~/Library/Logs/Claude/mcp.log`.

## Prerequisites

Set `PLUGIN_ROOT` to the absolute path of the `valuebot` folder and choose a
writable `PLUGIN_DATA`. Claude Desktop does **not** expand `${VAR}` or `~`, so
paste **absolute paths** everywhere. It also does **not** run `command` through a
shell — which is why the launcher is `sh` plus the script path. Run the one-time
SEC identity setup:

```bash
cd <PLUGIN_ROOT>/
./setup.sh example-user@gmail.com
```

## Option A — install the bundle (no JSON)

Valuebot ships an MCP Bundle (`.mcpb`): download `valuebot-<version>.mcpb` or
build it (`sh mcpb/build.sh`), then double-click it or use **Claude → Settings →
Extensions → Install extension**. The installer prompts for the SEC contact email
and passes it as `SEC_USER_AGENT`. Approve the tools (choose **Always allow**).

> **Verification status.** The bundle manifest and build script are authored
> against the documented MCP Bundle schema, but the double-click install was
> **not** exercised against a running Claude Desktop. Treat Option A as
> unverified and fall back to Option B if installation fails.

## Option B — manual configuration

### Where the config lives

| Platform | Path |
|:---|:---|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |

Open it from **Claude menu → Settings → Developer → Edit Config**.

### Case 1: the file does not exist

```json
{
  "mcpServers": {
    "vw-mcp": {
      "command": "sh",
      "args": ["<PLUGIN_ROOT>/mcp/run.sh"]
    }
  }
}
```

### Case 2: the file exists

Add `vw-mcp` as a sibling inside the existing `mcpServers` object and touch
nothing else. If the file has no `mcpServers` key (normal for a fresh install),
add a new `mcpServers` object **alongside** the existing keys. `install.sh`
handles this; to do it by hand, copy whatever is already in your file verbatim
and add only the `mcpServers` key.

The `env` block is optional; every setting has a default. For custom paths or
limits, use the canonical optional configuration from [[40-Platforms-Overview]].

## The `uv` / PATH trap

Claude Desktop launched from Finder/Start menu inherits a **minimal `PATH`** —
not your shell's. It may not find `uv` in `~/.local/bin` or `/opt/homebrew/bin`.
`run.sh` falls back to a host-local venv when `uv` is missing, but that still
needs a Python 3.11+ interpreter; macOS's `/usr/bin/python3` stub is **3.9**,
below the floor. Either install `uv` on the app's `PATH` or point the config at
an absolute interpreter path. If the connector appears but the server never
starts, check the log first.

## What does not carry over

| Part | Status in Claude Desktop |
|:---|:---|
| The 19 MCP tools | ✅ Available |
| The five `skills/` folders | ❌ Not loaded |
| The six personas | ❌ No sub-agents |

## Troubleshooting

- **`spawn uv ENOENT` / path errors:** replace every `<PLUGIN_ROOT>` /
  `<PLUGIN_DATA>` placeholder; Claude Desktop does not expand `~`.
- **Server never starts:** check `~/Library/Logs/Claude/mcp.log` before anything
  else — the minimal `PATH` is the usual cause.
- **`identity_not_configured`:** run `./setup.sh example-user@gmail.com` from the
  plugin root, then relaunch the app.
