# Thesis vault module

`thesis` is a **read-only** module: it reads a folder of the user's own research
notes and never writes, deletes, or reaches the network. It is the only data in
valuebot that cannot be re-downloaded, so it is the only thing you must back up.

## Public surface — module functions

```python
BYTE_CAP = 8 * 1024

def thesis_read(symbol: str, file: str | None = None,
                offset: int = 0, limit: int = BYTE_CAP) -> dict
def thesis_annotations(symbol: str, doc: str | None = None,
                       offset: int = 0, limit: int = 50) -> dict
def parse_front_matter(text: str) -> tuple[dict, str, str]
```

Read-only by construction: paths are normalised, resolved, and rejected if they
escape `{VW_THESIS_ROOT}/{TICKER}/`. No writes, no deletes, no network.

An empty vault returns `ok: true` with `has_thesis: false`; it is not an error.

## Vault layout

The `thesis` module reads plain files from `{VW_THESIS_ROOT}/{TICKER}/`:

```
{vault}/AAPL/
├── thesis.md                      YAML front matter + markdown body
├── attachments/                   research notes, PDFs (listed, not parsed)
└── .thesis/annotations/*.json     {"mtime": …, "annotations": [...]}
```

- Front matter is parsed by a small stdlib parser; PyYAML is not required.
- An empty or missing vault is normal: both tools return `ok: true` with an
  explicit note instead of an error.
- Path traversal outside the ticker directory is rejected before any file is
  opened.
- The module never writes to the vault.

Example `thesis.md`:

```markdown
---
ticker: AAPL
conviction: medium
last_reviewed: 2026-09-30
tags: [services, hardware, buyback]
---
Services mix keeps expanding; hardware cycle is the swing factor.
Watch: gross margin guidance, China share, buyback pace.
```

## Configuration

| Variable | `mcp.json` value | Default | Notes |
|:---|:---|:---|:---|
| `VW_THESIS_ROOT` | `/vw-data/theses` (LibreChat only) | `${PLUGIN_DATA}/theses` | read-only vault |
| `VW_THESIS_INDEX` | *(default)* | `${PLUGIN_DATA}/modules/thesis/index.sqlite` | vault lookup index |

Every harness other than LibreChat should leave `VW_THESIS_ROOT` unset to use
`<PLUGIN_DATA>/theses`.

## Tools

`thesis_read` · `thesis_annotations`. See [[21-Tools-Reference]] and
[[23-Research-Workflows]] (workflow 5 — thesis test).

> **Confidentiality.** If you put confidential material in the vault, treat it as
> confidential — the plugin has no encryption and no access control of its own.
