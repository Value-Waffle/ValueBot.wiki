# valuebot on LibreChat

This guide installs the valuebot Agent Plugin (one stdio MCP server, five skills,
six agents) into LibreChat. This is the **original target harness**. The general
idea, the 19 tools, the launch contract, the one-time SEC identity, and the
shared data root are all covered in [[10-Getting-Started]] — read that first.

> **No GUI installer or marketplace exists for LibreChat.** A plugin is
> discovered by placing a folder named `valuebot` inside the plugins directory.
> `./install.sh` intentionally does not support LibreChat; use this
> directory-and-volume procedure instead.

## Prerequisites

| Item | Check |
|:---|:---|
| LibreChat 0.8.8 or newer, running | `curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3080/` → `200` |
| A writable plugins directory | LibreChat creates `${PLUGIN_DATA}` on boot |
| `uv` inside the LibreChat container | `docker exec LibreChat which uv` → `/usr/bin/uv` |
| A real contact email | SEC requires a User-Agent that identifies you |

LibreChat reads two environment variables (defaults usually correct):
`DEPLOYMENT_PLUGINS_DIR` (default `/app/plugin`) and
`DEPLOYMENT_PLUGIN_DATA_DIR` (default `/app/data/plugins`).

## 1. Put the plugin where LibreChat can find it

LibreChat looks for plugins in **one specific folder**: a copy of the valuebot
project inside `DEPLOYMENT_PLUGINS_DIR`, and the copy's folder name must be
exactly `valuebot`.

```bash
git clone https://github.com/valuewaffle/valuebot valuebot
chmod +x valuebot/setup.sh
```

If you use Docker, share the folder with the container in
`docker-compose.override.yml`:

```yaml
services:
  api:
    volumes:
      - ./plugin:/app/plugin
      # also keep ./data:/app/data mounted for the data folder
```

## 2. Tell the SEC who you are (one time only)

```bash
docker exec LibreChat sh -lc \
  'PLUGIN_DATA=/app/data/plugins/valuebot /app/plugin/valuebot/setup.sh you@email.com'
```

Verify with `--show`. Notes: the image has **no `bash`** (use POSIX `sh`);
`HOME` is `/` and not writable, so the `UV_*` variables must point inside
`${PLUGIN_DATA}` (already done in `mcp.json`); `identity.json` is written `0600`
and survives plugin updates because it lives in the data dir.

## 3. Restart and confirm the plugin loaded

```bash
docker restart LibreChat
docker logs --since 5m LibreChat 2>&1 | grep -E 'agentPlugins|\[MCP\]'
```

Expect:

```text
[agentPlugins] Loaded 1 plugin(s) from /app/plugin: 5 skill(s), 1 MCP server(s)
[MCP][vw-mcp] Initialized in: 1086ms
[MCP] Initialized with 1 configured server and 19 tools.
```

## 4. Create the agents (optional)

The six personas are not part of the plugin manifest. Create them once in Agent
Builder — see [[22-Agents-and-Skills]].

## Troubleshooting

- **Tools do not appear:** run `setup.sh --doctor` inside the plugin directory;
  confirm the folder name is exactly `valuebot`; confirm the volume is mounted.
- **`identity_not_configured`:** run the one-time setup with the same
  `PLUGIN_DATA` the container uses.
- **Plugin skipped:** a plugin that fails validation logs
  `[agentPlugins] <diagnostic> (<location>)` and is skipped — the rest of
  LibreChat keeps running. Check `plugin.json` → `mcp.json` schema versions stay
  in step (a mismatch disables the MCP server with `mcp_version_mismatch`).

For Docker deployment details (volumes, backups, upgrades, multiple plugins), see
[[42-LibreChat-Deployment]]. For adding model providers, see [[43-Model-Endpoints]].
