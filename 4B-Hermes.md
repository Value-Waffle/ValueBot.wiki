# valuebot on Hermes Agent (Nous Research)

Hermes Agent is a listed **Agent Plugins 1.0** consumer, so valuebot installs as a
package with **no adapter**. The server is the same stdio MCP server, the five
skills are the same `SKILL.md` folders, and the data root is the same. Only the
launcher changes. See [[40-Platforms-Overview]] for the canonical launch contract.

## Prerequisites

Run the one-time SEC identity setup from the plugin root:

```bash
cd <PLUGIN_ROOT>/
./setup.sh example-user@gmail.com
```

## Path A — install as an Agent Plugins package (preferred)

```bash
hermes plugins install owner/repo
hermes plugins enable <name>
```

> **The plugin arrives DISABLED.** A freshly installed package is not active,
> not loaded and does not appear in the tool list until `hermes plugins enable
> <name>` has been run. **This is the single most common failure mode.** `plugins
> list` shows it as installed-but-disabled rather than as an error, so nothing
> looks wrong. `<name>` is the plugin name as Hermes reports it from `plugins
> list`; the repo slug (`owner/repo`) and the plugin name are not always
> identical.

Because Path A forwards the ambient environment, the 13 canonical keys must exist
in your shell or `.env`. Copy them verbatim:

```dotenv
EDGAR_LOCAL_DATA_DIR=<PLUGIN_DATA>/edgar
EDGAR_RATE_LIMIT_PER_SEC=5
EDGAR_HTTP_TIMEOUT=30
VW_MAX_HTML_MB=40
VW_MAX_FACTS_COMPANIES=100
VW_ENABLE_PRICE=0
VW_ARTIFACT_HTTP_PORT=0
VW_ARTIFACT_HTTP_HOST=127.0.0.1
VW_ARTIFACT_PUBLIC_BASE_URL=
UV_PROJECT_ENVIRONMENT=<PLUGIN_DATA>/uv-env
UV_CACHE_DIR=<PLUGIN_DATA>/uv-cache
UV_PYTHON_INSTALL_DIR=<PLUGIN_DATA>/uv-python
```

`${VAR}` is forwarded from the shell or a `.env`; `${userHome}` and
`${workspaceFolder}` are supported. Legacy **SSE** servers are skipped — valuebot
is stdio, so this does not affect us.

## Path B — manual `~/.hermes/config.yaml`

Use when you cannot install packages, or want an explicit env block. Hermes reads
MCP servers from a top-level `mcp_servers` key.

```yaml
mcp_servers:
  vw-mcp:
    command: sh
    args:
      - <PLUGIN_ROOT>/mcp/run.sh
    env:
      EDGAR_LOCAL_DATA_DIR: <PLUGIN_DATA>/edgar
      EDGAR_RATE_LIMIT_PER_SEC: "5"
      EDGAR_HTTP_TIMEOUT: "30"
      VW_MAX_HTML_MB: "40"
      VW_MAX_FACTS_COMPANIES: "100"
      VW_ENABLE_PRICE: "0"
      VW_ARTIFACT_HTTP_PORT: "0"
      VW_ARTIFACT_HTTP_HOST: 127.0.0.1
      VW_ARTIFACT_PUBLIC_BASE_URL: ""
      UV_PROJECT_ENVIRONMENT: <PLUGIN_DATA>/uv-env
      UV_CACHE_DIR: <PLUGIN_DATA>/uv-cache
      UV_PYTHON_INSTALL_DIR: <PLUGIN_DATA>/uv-python
```

> **UNVERIFIED detail:** the top-level `mcp_servers` key is verified from the
> Hermes adapter matrix; the nested entry keys (`command`, `args`, `env`) are
> shown in the MCP stdio convention shared by every other client and have not been
> confirmed verbatim for Hermes. Replace every `<PLUGIN_ROOT>` / `<PLUGIN_DATA>`
> before saving.

## Skills

Hermes reads skills from `~/.hermes/skills/` (agentskills.io). Copy the five
unchanged:

```bash
mkdir -p ~/.hermes/skills
cp -R <PLUGIN_ROOT>/skills/grounded-citation        ~/.hermes/skills/
cp -R <PLUGIN_ROOT>/skills/hypothesis-analysis      ~/.hermes/skills/
cp -R <PLUGIN_ROOT>/skills/ratio-analysis           ~/.hermes/skills/
cp -R <PLUGIN_ROOT>/skills/dcf-valuation            ~/.hermes/skills/
cp -R <PLUGIN_ROOT>/skills/semantic-report-reading  ~/.hermes/skills/
```

Skills are namespaced `<plugin>:<skill>` (e.g. `valuebot:grounded-citation`).

## Personas

**UNVERIFIED detail.** Agent Plugins packages may carry an `agents/` folder that
the client maps to personas, but the exact mapping, file naming and frontmatter
for Hermes are not documented. Until confirmed, treat the six personas as *not
installed* — the behaviour that matters is already carried by the five skills and
the MCP tool descriptions. The canonical persona text lives in
`agent-builder-exports/` if you want to paste instructions manually.

## Verify it worked

Call `ping` first — four modules `ready`. Then call any data tool; until
`./setup.sh` has been run it returns `identity_not_configured`, which means **the
wiring is correct** and only the SEC identity is missing.

## Troubleshooting

| Symptom | Cause | Fix |
|:---|:---|:---|
| Installed, but no tools appear | The plugin is still **disabled** | `hermes plugins enable <name>` |
| Every data call fails with `identity_not_configured` | Expected before setup | `./setup.sh example-user@gmail.com` |
| Server fails to spawn, path/`ENOENT` | Unsubstituted `<PLUGIN_ROOT>` / `<PLUGIN_DATA>` | Use absolute paths |
| Env vars missing after redaction | Set in a shell Hermes does not inherit | Put them in the `.env` Hermes reads, or use Path B's `env:` block |
| A module reads `unavailable` | Its dependency failed to import or data root unwritable | Check `error_code` in the payload and `EDGAR_LOCAL_DATA_DIR` |
