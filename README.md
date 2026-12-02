# CheckBeforeYouShop developer kit

OpenAPI description, reference clients, a local MCP server, a quick-lookup extension prototype, an agent-correctness eval suite, and a low-volume contract check for the public CheckBeforeYouShop API. This kit does not host the service or its hosted MCP server.

## What is in the kit

| Path | What it is | Start here |
| --- | --- | --- |
| [`openapi.yaml`](openapi.yaml) | OpenAPI 3.1 description of the five public endpoints, error shapes and caching | `check_contract.py --offline` |
| [`sdk/typescript/`](sdk/typescript/README.md) | Zero-dependency TypeScript client with unit-safe rate helpers and offline fixture mode | `npm ci && npm run build && npm test` |
| [`python/`](python/README.md) | Standard-library Python client and `cbys` command-line tool | `python3 -m unittest discover -s python/tests` |
| [`mcp/`](mcp/) | Hosted MCP client config templates for Cursor, VS Code, and Codex | [Hosted MCP server](#hosted-mcp-server) |
| [`mcp-server/`](mcp-server/README.md) | Local stdio MCP server wrapping the public API, with tool outputs grouped by native unit | `npm ci && npm run build && npm test` |
| [`extension/`](extension/README.md) | Local-only browser extension prototype and offline demo page | `npm ci && npm test` |
| [`evals/`](evals/RUNBOOK.md) | 42 shopper prompts with traps (unit mixing, stale rows, ambiguous names, bonuses) and a grader | `python3 -m unittest discover -s evals/tests` |
| [`fixtures/`](fixtures/README.md) | Real API responses captured on 2026-11-22, plus clearly labelled synthetic cases | read-only test data |

Nothing in this kit is published to npm or PyPI. Install from a git checkout as each README describes.

Every component follows the same rules: rates are grouped and ranked only within one `rate_unit` and `rate_kind`; one-time bonuses are never ranked against earn rates; "up to" ceilings stay labelled; stale rows keep their own `last_confirmed_at`; a missing row means no tracked listing, not proof of no offer; and outputs keep `page_url`, `go_url`, attribution and disclosure.

## Quick start

```sh
python3 example.py
python3 example.py nike --program cash
python3 example.py Nike --program delta
```

The example defaults to the Nike store and prints all tracked rate rows unless `--program` is given. It resolves exact slug, name, or domain first; ambiguous matches are reported for you to disambiguate. It preserves each row's program, native unit, rate kind, stale state, last confirmation, and linked store page. It does not rank across programs or currencies. A missing matching row is reported cleanly. The example uses only the Python standard library.

To validate the API description against the committed fixtures (no network), then against a small live sample:

```sh
python3 -m pip install -r requirements-check.txt
python3 check_contract.py --offline --strict
python3 check_contract.py --strict   # at most 8 serial live GETs
```

## Public JSON API

Base URL: `https://checkbeforeyoushop.com`

| GET path | Purpose |
| --- | --- |
| `/api/v1/search.json?q={query}` | Resolve a store or portal name. |
| `/api/v1/merchants/{slug}.json` | Store verdict, best rates by native unit, full portal rate rows, outbound links. |
| `/api/v1/portals.json` | Portal directory and coverage/freshness metadata. |
| `/api/v1/portals/{portal}.json` | Portal profile and top rates. |
| `/api/v1/highs.json` | Rates currently at or near observed highs. |

Successful responses wrap endpoint data in `data`, alongside `data_as_of`, `source`, `attribution`, and `disclosure`. `data_as_of` can be null. Rate values retain their original `rate_unit`; do not compare points, miles, percentages, or flat bonuses as if they share a scale. Store rows include `program`, `rate_kind`, `is_stale`, `last_confirmed_at`, and `go_url`. For a page link use the store's `page_url`.

Store detail includes the current verdict, but does not promise a structured percentile or highest-yet metric. Raw rate-change history (`get_rate_history`) is MCP-only: 21 days on anonymous preview and free keys (up to 100 entries per call), and the full recorded archive on premium account keys (up to 250 entries per call). Any store can lack a listing in a given portal.

## Hosted MCP server

Hosted MCP endpoint: `https://checkbeforeyoushop.com/mcp`. It is a stateless Streamable HTTP endpoint advertising seven tools; direct JSON-RPC clients send `POST` with `Accept: application/json, text/event-stream`.

### Access tiers and authentication

- **Anonymous preview:** up to **10 unique stores per 4 hours** without an account. Re-checking the same store across tools within 4 hours counts once; `search_stores` and `get_portal` do not consume preview slots. `get_rate_history` covers 21 days (up to 100 entries per call).
- **Free personal API key:** sign in to a free CheckBeforeYouShop.com account and generate a `cbys_...` key at [https://checkbeforeyoushop.com/account/agents](https://checkbeforeyoushop.com/account/agents) for **60/hr · 300/day** per account across all active keys, plus 21-day `get_rate_history` (up to 100 entries per call).
- **Premium account API key:** **200/hr · 1,500/day** per account across all active keys, plus **full recorded rate history** on `get_rate_history` (up to 250 entries per call) instead of the 21-day window.

Personal API key limits apply **per account** across all active keys. Send your key in the `Authorization: Bearer cbys_...` header (or `X-API-Key: cbys_...`). Never pass API keys in URLs or query strings.

### Cursor

Copy [`mcp/cursor.json`](mcp/cursor.json) to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global). The template defaults to the keyless 10-store / 4-hour anonymous preview so Cursor works out of the box even when launched from the macOS Dock or a GUI launcher without shell exports. You can also configure the server in Cursor Settings -> Tools & MCP.

With a personal API key:

```json
{
  "mcpServers": {
    "cbys": {
      "url": "https://checkbeforeyoushop.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:CBYS_API_KEY}"
      }
    }
  }
}
```

Export `CBYS_API_KEY` in the environment Cursor sees before using this block. GUI-launched Cursor usually does not inherit exports from `~/.zshrc` or `~/.bashrc`; launch Cursor from a terminal with `CBYS_API_KEY` exported, set an OS-level environment variable, or configure the key in Cursor Settings -> Tools & MCP (or global `~/.cursor/mcp.json`). If `CBYS_API_KEY` is unset, Cursor sends an empty `Authorization: Bearer ` header and gets HTTP `401` instead of falling back to the anonymous preview. Never commit plaintext API keys to `.cursor/mcp.json`. The config format follows [Cursor's MCP documentation](https://cursor.com/docs/mcp).

### VS Code

Copy [`mcp/vscode.json`](mcp/vscode.json) to `.vscode/mcp.json`. The template defaults to the keyless 10-store / 4-hour anonymous preview out of the box. VS Code also supports `MCP: Add Server`.

With a personal API key:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "cbys_api_key",
      "description": "CheckBeforeYouShop personal API key (cbys_...)",
      "password": true
    }
  ],
  "servers": {
    "cbys": {
      "type": "http",
      "url": "https://checkbeforeyoushop.com/mcp",
      "headers": {
        "Authorization": "Bearer ${input:cbys_api_key}"
      }
    }
  }
}
```

This uses VS Code's `inputs` password prompt (`${input:cbys_api_key}`) so your key stays out of `.vscode/mcp.json` and version control. Do not leave the prompt empty (an empty value sends `Authorization: Bearer ` and returns HTTP `401`; use the keyless `mcp/vscode.json` template for the anonymous preview). Never commit plaintext keys to `.vscode/mcp.json`. The config format follows [VS Code MCP setup](https://code.visualstudio.com/docs/agent-customization/mcp-servers) and its [configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration).

### Claude Code

Anonymous preview:

```sh
claude mcp add --transport http cbys https://checkbeforeyoushop.com/mcp
```

With a personal API key:

```sh
export CBYS_API_KEY="YOUR_CBYS_API_KEY"
claude mcp add --transport http cbys https://checkbeforeyoushop.com/mcp --header "Authorization: Bearer $CBYS_API_KEY"
```

`$CBYS_API_KEY` must be exported in your shell before running `claude mcp add`. Because double quotes expand `$CBYS_API_KEY` immediately, an unset variable writes an empty `Bearer` header and fails with HTTP `401`, and rotating your key requires re-running the command. Never combine an expanded key with `--scope project` (that writes your secret into a committed `.mcp.json`). Command format follows [Claude Code MCP docs](https://code.claude.com/docs/en/mcp).

### Codex

Config template for `~/.codex/config.toml` (or project `.codex/config.toml`): [`mcp/codex.toml`](mcp/codex.toml). Export `CBYS_API_KEY` in your shell so Codex reads `bearer_token_env_var = "CBYS_API_KEY"`, or omit `bearer_token_env_var` to use the 10-store / 4-hour anonymous preview. You can also add it with the Codex CLI:

```sh
# Anonymous preview
codex mcp add cbys --url https://checkbeforeyoushop.com/mcp

# With personal API key
codex mcp add cbys --url https://checkbeforeyoushop.com/mcp --bearer-token-env-var CBYS_API_KEY
```

### Claude Desktop and personal agents

Claude Desktop's `claude_desktop_config.json` only accepts local `stdio` servers and does not configure custom `Authorization: Bearer` headers on remote URLs natively. For the anonymous 10-store / 4-hour preview, add `https://checkbeforeyoushop.com/mcp` via Settings -> Connectors (same as Claude Web and ChatGPT Web until OAuth sign-in is added). For personal API key access in Claude Desktop, bridge through `mcp-remote` (`npx -y mcp-remote https://checkbeforeyoushop.com/mcp --header "Authorization: Bearer ${CBYS_API_KEY}"`) in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "cbys": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://checkbeforeyoushop.com/mcp",
        "--header",
        "Authorization: Bearer ${CBYS_API_KEY}"
      ],
      "env": {
        "CBYS_API_KEY": "YOUR_CBYS_API_KEY"
      }
    }
  }
}
```

Keep `claude_desktop_config.json` local and out of version control when it holds a personal key.

For Instinct, OpenClaw/Hermes, and custom Streamable HTTP clients that support custom headers, point the client at `https://checkbeforeyoushop.com/mcp` and configure `Authorization: Bearer YOUR_CBYS_API_KEY` (or `X-API-Key: YOUR_CBYS_API_KEY`) through the client's secret store or environment variables (omit the header for the anonymous preview). Direct Streamable HTTP requests send `POST https://checkbeforeyoushop.com/mcp` with `Accept: application/json, text/event-stream` and `Authorization: Bearer YOUR_CBYS_API_KEY`.

Claude Web and ChatGPT Web custom connectors use the 10-store / 4-hour anonymous preview until OAuth sign-in is added.

### Attribution

Assistants and apps using the hosted MCP server or public JSON API must credit **CheckBeforeYouShop.com** by name, link to each returned `page_url`, and keep `data_as_of`, per-row freshness (`last_confirmed_at` and `is_stale`), and the response disclosure intact.

These client config examples are derived from official client documentation; the external clients were not independently installed and tested live as part of this kit validation.

## Data and license

The API data is free to use with attribution and a link to each item's `page_url`; carry the response disclosure when re-serving rates. The MIT license applies to this kit's code and specification only. It does not license service data or scraped source material.

## Contract checks

`check_contract.py` validates the OpenAPI document with `openapi-spec-validator`. `--offline` validates every committed fixture, including the 400 and 404 error bodies, against its response schema. Live mode sends at most eight serial, throttled GETs. Both modes run semantic checks on every payload: known `rate_unit` and `rate_kind` pairs, at most one leader per unit that exists in the full rate list, canonical `page_url` and `/go/` links, `data_as_of` matching the newest row, and feed counts. `--strict` warns on undocumented fields. Exit codes: 0 ok, 1 contract failure, 2 network unavailable. It never requests a `go_url` and uses no credentials. CI runs the offline check and a TypeScript type-generation check on every push and pull request, and the live check weekly or manually.

## Validation and limits

The OpenAPI specification was re-audited against the service source and validated against live samples on November 22, 2026. Hosted MCP access limits and client configuration examples were updated on December 2, 2026 against official client documentation and local JSON/TOML syntax checks; external editor and desktop clients were not independently installed and tested live, and custom connector support varies by client plan and device.

For Delta SkyMiles, read the matching row in the full `rates` list. Delta may be absent from `best_rates` because another miles program leads that unit. The store-wide `data_as_of` is the newest confirmation in the response; check Delta's own `last_confirmed_at` and stale flag before quoting it. No Delta row means no tracked listing was returned, not proof that no offer exists.
