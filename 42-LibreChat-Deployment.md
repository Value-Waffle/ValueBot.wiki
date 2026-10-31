# LibreChat deployment (Docker)

Deploying valuebot in a self-hosted, Dockerised LibreChat. Verified against
LibreChat **0.8.8** (`librechat-ai/librechat-dev:latest`), Agent Plugins schema
**1.0.0**, Python 3.13 built by `uv` inside the container.

## How LibreChat loads plugins

| Step | Behaviour |
|:---|:---|
| Scan | immediate subdirectories of `DEPLOYMENT_PLUGINS_DIR` (default `/app/plugin`) |
| Manifest | `plugin.json` must match the 1.0.0 schema exactly, or the plugin is rejected |
| MCP | `mcp.json` must be valid and its `$schema` version must match `plugin.json` |
| Substitution | `${PLUGIN_ROOT}` and `${PLUGIN_DATA}` expand in `env` values, `args` and `cwd` — not in `command` |
| Spawn | `command` must be a bare executable (`uv`), with `cwd` inside the plugin or data root |
| Data dir | `${DEPLOYMENT_PLUGIN_DATA_DIR}/<plugin name>` is created on boot |
| Tools | exposed as `<tool>_mcp_vw-mcp`; nothing is auto-attached to a chat |

Success logs:

```text
[agentPlugins] Loaded 1 plugin(s) from /app/plugin: 5 skill(s), 1 MCP server(s)
[MCP][vw-mcp] Initialized in: 1086ms
[MCP] Initialized with 1 configured server and 19 tools.
```

## 1. Environment

Set these in `docker-compose.override.yml` (or `.env`), not in the plugin:

```yaml
services:
  api:
    environment:
      - DEPLOYMENT_PLUGINS_DIR=/app/plugin
      - DEPLOYMENT_PLUGIN_DATA_DIR=/app/data/plugins
      - DEPLOYMENT_PLUGIN_HOOKS=false      # valuebot ships no hooks
    volumes:
      - ./plugin:/app/plugin
      - ./librechat.yaml:/app/librechat.yaml:ro
      # optional thesis vault:
      - "/path/to/theses:/vw-data/theses:ro"
```

Use the same `${PLUGIN_DATA}` volume across restarts, or every restart re-syncs
facts and re-parses filings.

## 2. Place the plugin

```bash
git clone <valuebot-repo> ./plugin/valuebot
chmod +x ./plugin/valuebot/setup.sh
```

Keep the directory name `valuebot` so the paths in the docs and in
`agent-builder-exports/` match.

## 3. One-time SEC User-Agent

```bash
docker exec LibreChat sh -lc \
  'PLUGIN_DATA=/app/data/plugins/valuebot /app/plugin/valuebot/setup.sh you@email.com'
```

The image has **no `bash`**; `setup.sh` is POSIX `sh`. `identity.json` is
written `0600` and survives plugin updates because it lives in the data dir.

## 4. Prime the Python environment

`uv` builds `${PLUGIN_DATA}/uv-env` on first spawn (60–120 s). Prime it to avoid
a first-call timeout:

```bash
docker exec LibreChat sh -lc '
  PLUGIN_DATA=/app/data/plugins/valuebot \
  UV_PROJECT_ENVIRONMENT=/app/data/plugins/valuebot/uv-env \
  UV_CACHE_DIR=/app/data/plugins/valuebot/uv-cache \
  UV_PYTHON_INSTALL_DIR=/app/data/plugins/valuebot/uv-python \
  uv sync --project /app/plugin/valuebot/mcp'
```

## 5. Restart and verify

```bash
docker restart LibreChat
for i in $(seq 1 60); do
  code=$(curl -s -o /dev/null -w '%{http_code}' http://localhost:3080/)
  [ "$code" != "000" ] && break; sleep 2
done
docker logs --since 5m LibreChat 2>&1 | grep -E 'agentPlugins|\[MCP\]'
```

Functional checks: `ping` → four modules `ready`, `identity_configured: true`;
`symbol_resolve("AAPL")` → CIK 320193; `filing_list("AAPL", forms=["10-K"])` →
recent accessions; `ratio_compute("AAPL", ["gross_margin","roe"])` → values plus
citations; `dcf_compute("AAPL", assumptions_only=true)` → assumption table with
WACC and terminal growth marked `default`.

## 6. Volumes and backups

Every cache is rebuildable from SEC. The vault is the only irreplaceable data.

| Path | Content | Backup |
|:---|:---|:---|
| `${PLUGIN_DATA}/identity.json` | SEC User-Agent | optional |
| `${PLUGIN_DATA}/modules/*/cache.sqlite`, `manifest.sqlite` | caches, index | no |
| `${PLUGIN_DATA}/modules/reports/artifacts/` | parsed sections + raw HTML | no |
| `${PLUGIN_DATA}/edgar/` | edgartools HTTP cache | no |
| `${PLUGIN_DATA}/uv-env/`, `uv-cache/`, `uv-python/` | Python environment | no |
| `${VW_THESIS_ROOT}` | your thesis vault | **yes** |

To reclaim space without losing configuration:

```bash
docker exec LibreChat rm -rf /app/data/plugins/valuebot/modules/reports/artifacts/*
docker exec LibreChat rm -rf /app/data/plugins/valuebot/edgar
```

## 7. Upgrades

```bash
rsync -a --delete \
  --exclude '.git' --exclude '.venv' --exclude '.test-data' \
  --exclude '.probe-live' --exclude '.pytest_cache' --exclude '__pycache__' \
  <repo>/valuebot/ ./plugin/valuebot/
docker restart LibreChat
```

Never `--delete` the data dir. A new dependency triggers a `uv` re-sync on the
next spawn. On a downgrade, delete `${PLUGIN_DATA}/modules/*` so the older code
rebuilds its tables.

## 8. Multiple plugins

Several plugin directories can coexist; each gets its own subdirectory under
`${DEPLOYMENT_PLUGIN_DATA_DIR}`.
