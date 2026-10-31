# valuebot on Gemini CLI

Installs the valuebot stdio MCP server, five shared skills, and six Gemini CLI
custom commands that approximate the valuebot personas. See
[[40-Platforms-Overview]] for the canonical launch contract.

> **Two things to know before you start.**
> 1. **The model choice is constrained.** Gemini CLI authenticates only through
>    Google sign-in / Code Assist, a Gemini API key, or Vertex AI. There is **NO
>    documented OpenAI-compatible provider**, so **DeepSeek models CANNOT back
>    Gemini CLI** — unlike every other harness. valuebot still works here; only
>    the model you drive it with is constrained to Gemini.
> 2. **Environment inheritance is redacted.** Variables are expanded *only*
>    inside the `env` block, and inherited base-environment names matching
>    `KEY|TOKEN|SECRET|PASSWORD|AUTH|CREDENTIAL` are stripped. All 13 valuebot
>    variables must be listed **explicitly** in `env`.

## Prerequisites

Set `PLUGIN_ROOT` to the absolute path of the plugin repository and choose a
writable `PLUGIN_DATA`. Gemini CLI does **not** reliably expand `~` — paste
absolute paths. Run the one-time SEC identity setup:

```bash
cd <PLUGIN_ROOT>/
./setup.sh example-user@gmail.com
```

## User `settings.json`

Create or edit `~/.gemini/settings.json` (project scope: `.gemini/settings.json`).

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
      },
      "cwd": "<PLUGIN_ROOT>/mcp",
      "timeout": 600000,
      "trust": false
    }
  }
}
```

### Schema notes

| Key | Required | Notes |
|:---|:---|:---|
| `command` | yes | **string** — the executable only: `"sh"`. Not an array. |
| `args` | no | array of strings — `["<PLUGIN_ROOT>/mcp/run.sh"]`. |
| `env` | no | object of strings — not `environment`. |
| `cwd` | no | working directory for the spawned process. |
| `timeout` | no | integer, **milliseconds** — default `600000`. Do not paste seconds. |
| `trust` | no | **boolean only** — `true` bypasses **all** tool confirmations. Default `false`. |
| `includeTools` / `excludeTools` | no | allow/deny lists of tools. |

`$VAR` / `${VAR}` expand **only inside `env`**; an undefined variable expands to
an empty string silently. The inherited base environment is redacted, so **list
all 13 valuebot variables explicitly** — never rely on the parent shell.

## Guided install

```bash
gemini mcp add vw-mcp sh <PLUGIN_ROOT>/mcp/run.sh \
  --env EDGAR_LOCAL_DATA_DIR=<PLUGIN_DATA>/edgar \
  --env EDGAR_RATE_LIMIT_PER_SEC=5 --env EDGAR_HTTP_TIMEOUT=30 \
  --env VW_MAX_HTML_MB=40 --env VW_MAX_FACTS_COMPANIES=100 \
  --env VW_ENABLE_PRICE=0 --env VW_ARTIFACT_HTTP_PORT=0 \
  --env VW_ARTIFACT_HTTP_HOST=127.0.0.1 --env VW_ARTIFACT_PUBLIC_BASE_URL= \
  --env UV_PROJECT_ENVIRONMENT=<PLUGIN_DATA>/uv-env \
  --env UV_CACHE_DIR=<PLUGIN_DATA>/uv-cache \
  --env UV_PYTHON_INSTALL_DIR=<PLUGIN_DATA>/uv-python
```

## Skills

Copy all five unchanged into `~/.gemini/skills/` (user) or `.gemini/skills/`
(project) or `.agents/skills/` (shared). Skills are **not auto-loaded** — they
activate through an `activate_skill` tool that prompts for consent.

## Personas as custom commands

Gemini CLI has **no sub-agent file format**. Approximate the six personas as
custom commands (one TOML per persona) under `~/.gemini/commands/` (user) or
`.gemini/commands/` (project). A subdirectory becomes a namespace:
`commands/vw/audit.toml` is invoked as `/vw:audit`.

```toml
description = "Plan evidence, dispatch specialists, run the citation audit gate"
prompt = """
You are vw-orchestrator. Plan the evidence needed for this request, dispatch
the specialist roles, and refuse to return an answer whose claims are not
grounded in valuebot tool output. Activate the grounded-citation skill first.

Request: {{args}}
"""
```

After editing, run `/commands reload`.

## `GEMINI.md` for persistent context

Add a `GEMINI.md` at the project root (or `~/.gemini/GEMINI.md`) for context that
should always be present — the launch contract, the 13 variables, the "no claim
without a citation" rule.

## Approvals

`--approval-mode default` (prompt), `auto_edit` (auto-approve edits), `yolo`
(auto-approve everything), `plan` (read-only). For valuebot research the evidence
flow is read-only, so `--approval-mode plan` or an `--allowed-tools` allowlist
covering the 19 tools gives a smooth run without the blanket risk of `yolo`. A
server-level `trust: true` bypasses confirmations regardless of approval mode.

## Verify it worked

Start with `--debug` and run `/mcp`. `vw-mcp` should be connected with 19 tools.
Then ask for the health check (`ping`) — four modules `ready`.
