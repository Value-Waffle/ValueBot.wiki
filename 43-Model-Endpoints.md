# Model endpoints

Adding OpenAI-compatible providers (DeepSeek, OpenCode Go, OpenCode Zen) to a
self-hosted LibreChat. Verified against **LibreChat 0.8.x**, `librechat.yaml`
version **1.3.17**. valuebot itself is model-agnostic — it only needs an
endpoint that supports **tool calling**. Everything below is optional
infrastructure. Ready-to-merge block: `endpoints.example.yaml`.

## 1. Get an API key

| Provider | Where | Env var | Base URL |
|:---------|:------|:--------|:---------|
| **DeepSeek** | <https://platform.deepseek.com> → API keys | `DEEPSEEK_API_KEY` | `https://api.deepseek.com/v1` |
| **OpenCode Go** | <https://opencode.ai> → Zen / billing | `OPENCODE_GO_API_KEY` | `https://opencode.ai/zen/go/v1` |
| **OpenCode Zen** | <https://opencode.ai> → Zen / billing | `OPENCODE_API_KEY` | `https://opencode.ai/inference/v1` |

All three are bearer tokens. Do not commit them and do not paste them into
`librechat.yaml` — LibreChat interpolates `${VAR}` from its process environment.

## 2. Provide the API keys

**Option A — persisted in LibreChat's `.env`:**

```dotenv
DEEPSEEK_API_KEY=sk-...
OPENCODE_GO_API_KEY=go_...
OPENCODE_API_KEY=oc_...
```

Restart the container after editing `.env`.

**Option B — passed from your shell at `up` time (nothing on disk):**

```yaml
services:
  api:
    environment:
      - DEEPSEEK_API_KEY=${DEEPSEEK_API_KEY:-}
      - OPENCODE_GO_API_KEY=${OPENCODE_GO_API_KEY:-}
      - OPENCODE_API_KEY=${OPENCODE_API_KEY:-}
```

```bash
export DEEPSEEK_API_KEY=sk-...
docker compose up -d
```

A variable that is set but **not exported** is invisible to Compose. After a
yaml-only edit, `docker compose restart api` is enough; `up -d` is a no-op when
nothing else changed.

## 3. Merge into `librechat.yaml`

**Merge** the `version`, `cache` and `endpoints` sections — do not replace the
file, or you will lose your other settings.

```yaml
version: 1.3.17
cache: true

endpoints:
  custom:
    - name: 'DeepSeek'
      apiKey: '${DEEPSEEK_API_KEY}'
      baseURL: 'https://api.deepseek.com/v1'
      models:
        default: ['deepseek-flash', 'deepseek-v4-pro']
        fetch: true
      titleConvo: true
      titleModel: 'deepseek-flash'
      dropParams: ['frequency_penalty', 'presence_penalty']
      modelDisplayLabel: 'DeepSeek'
    - name: 'OpenCode Go'
      apiKey: '${OPENCODE_GO_API_KEY}'
      baseURL: 'https://opencode.ai/zen/go/v1'
      models:
        default: ['deepseek-v4.1-flash', 'glm-5.3', 'kimi-k2.7-code', 'qwen3.8-max']
        fetch: false
      titleConvo: true
      titleModel: 'deepseek-v4.1-flash'
      dropParams: ['frequency_penalty', 'presence_penalty']
      modelDisplayLabel: 'OpenCode Go'
    - name: 'OpenCode Zen'
      apiKey: '${OPENCODE_API_KEY}'
      baseURL: 'https://opencode.ai/inference/v1'
      models:
        default: ['deepseek-v4.1-flash', 'glm-5.3', 'kimi-k2.7-code', 'minimax-m3']
        fetch: true
      titleConvo: true
      titleModel: 'deepseek-v4.1-flash'
      modelDisplayLabel: 'OpenCode Zen'
```

Validate before restarting:

```bash
python -c "import yaml,sys; yaml.safe_load(open('librechat.yaml')); print('ok')"
docker compose restart api
```

## 4. OpenCode Go catalogue notes

`GET https://opencode.ai/zen/go/v1/models` returns **37 ids** with no context
length, pricing, or capability flags. A LibreChat **custom** endpoint only
speaks OpenAI chat completions, so avoid ids that live on other routes
(`gpt-5.6-luna`, `gpt-6-luna`, `claude-haiku-5-5`, `gemini-4-argon-contributor`).
The curated `models.default` lists in `endpoints.example.yaml` follow that split.
If you set `fetch: true`, LibreChat merges all 37 ids into the picker — the four
excluded ones will error on the first message.

See [[41-LibreChat]] for plugin install and [[42-LibreChat-Deployment]] for the
Docker deployment.
