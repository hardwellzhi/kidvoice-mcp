# KidVoice MCP Server (`com.kid-voices-ai/kidvoice`)

[![KidVoice MCP connector](https://glama.ai/mcp/connectors/com.kid-voices-ai/kidvoice/badges/score.svg)](https://glama.ai/mcp/connectors/com.kid-voices-ai/kidvoice)

Official remote **Model Context Protocol (MCP)** server documentation, client configurations, registry manifest, and workflow examples for **[KidVoice](https://kid-voices-ai.com)** — the expressive AI child, character, and storybook voice generator.

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.kid--voices--ai%2Fkidvoice-blue)](https://registry.modelcontextprotocol.io/v0.1/servers/com.kid-voices-ai%2Fkidvoice/versions/latest)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP-2ea44f)](https://kid-voices-ai.com/developers)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-6BA539)](https://kid-voices-ai.com/api/v1/openapi.json)
[![License: MIT](https://img.shields.io/badge/Docs%20%26%20Examples-MIT-lightgrey.svg)](./LICENSE)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hardwellzhi-kidvoice-mcp-0c88af68/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hardwellzhi-kidvoice-mcp-0c88af68)


Connect Claude Code, Claude Desktop, Cursor, VS Code, Windsurf, or any Streamable HTTP MCP client directly to **`https://kid-voices-ai.com/api/mcp`** — no local runtime or installation required.

---

## Highlights

- **Keyless voice auditioning**: Call `list_voices` with no API key to browse **133 public voices** (including **71 curated child & youth voices**, alongside 40 Studio adult narrators and 3 Group Voice presets in Studio) with direct `preview_url` audio samples.
- **Single-speaker & multi-character audio**: Generate 44.1kHz WAV or MP3 speech (`generate_speech`) or up to 20-turn merged continuous dialogues (`generate_dialogue`) with pooled character billing.
- **Expressive direction**: Supports KidVoice 2.0 Studio (`v2`) and Acting (`v2_acting`) models, optional AI `auto_tag` direction (`storybook`, `playful`, `bedtime`, `educational`), and inline cues such as `[excited]`, `[whispering]`, `[laugh]`, `[pause:0.5s]`, and `<emphasis>word</emphasis>`.
- **Retry-safe billing**: Built-in `idempotency_key` deduplication (24 hours) prevents duplicate charges on retries.
- **Cross-device ChatGPT support**: Use the hosted OpenAPI 3.1 schema (`https://kid-voices-ai.com/api/v1/openapi.json`) with ChatGPT Custom GPT Actions for synced Web, iOS, and Android access.

---

## Live Endpoints

| Surface | URL |
| --- | --- |
| **Remote MCP (Streamable HTTP)** | `https://kid-voices-ai.com/api/mcp` |
| **Official MCP Registry Entry** | [`com.kid-voices-ai/kidvoice`](https://registry.modelcontextprotocol.io/v0.1/servers/com.kid-voices-ai%2Fkidvoice/versions/latest) |
| **MCP Server Card (SEP-2127)** | `https://kid-voices-ai.com/api/mcp/server-card` |
| **AI Catalog** | `https://kid-voices-ai.com/.well-known/ai-catalog.json` |
| **OpenAPI 3.1 Specification** | `https://kid-voices-ai.com/api/v1/openapi.json` |
| **Developer Documentation** | https://kid-voices-ai.com/developers |
| **Child Voice Catalog** | https://kid-voices-ai.com/kid-text-to-speech |

Protocol versions supported: `2025-11-25`, `2025-06-18`.

---

## Quick Start

### 1. Try `list_voices` Instantly (No API Key Required)

```bash
curl -sS -X POST https://kid-voices-ai.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "list_voices",
      "arguments": { "locale": "en", "limit": 5 }
    }
  }'
```

### 2. Claude Code

```bash
# Public voice discovery (no API key needed)
claude mcp add --transport http kidvoice https://kid-voices-ai.com/api/mcp

# Full access including speech & dialogue generation (KidVoice Premium API key)
claude mcp add --transport http kidvoice https://kid-voices-ai.com/api/mcp \
  --header "Authorization: Bearer kv_live_YOUR_API_KEY"
```

### 3. Cursor (`.cursor/mcp.json`)

See [`examples/mcp-configs/cursor.mcp.json`](./examples/mcp-configs/cursor.mcp.json):

```json
{
  "mcpServers": {
    "kidvoice": {
      "url": "https://kid-voices-ai.com/api/mcp",
      "headers": {
        "Authorization": "Bearer kv_live_YOUR_API_KEY"
      }
    }
  }
}
```

### 4. VS Code / GitHub Copilot (`.vscode/mcp.json`)

See [`examples/mcp-configs/vscode.mcp.json`](./examples/mcp-configs/vscode.mcp.json):

```json
{
  "servers": {
    "kidvoice": {
      "type": "http",
      "url": "https://kid-voices-ai.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${input:kidvoice_api_key}"
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "kidvoice_api_key",
      "description": "KidVoice Premium API Key (kv_live_...)",
      "password": true
    }
  ]
}
```

### 5. ChatGPT (Web, iOS & Android)

For cloud-synced cross-device access in ChatGPT, create a private Custom GPT (**Only me**), import `https://kid-voices-ai.com/api/v1/openapi.json` under **Actions**, and configure **Authentication → API Key → Bearer** with your `kv_live_...` key. Full walkthrough: https://kid-voices-ai.com/developers.

---

## Available MCP Tools (5)

| Tool | Auth | Read-only | Description |
| --- | --- | --- | --- |
| `list_voices` | **None (public)** | Yes | Search and filter curated child & character voices (`locale`, `gender`, `search`, `offset`, `limit`) with direct `preview_url` audio samples. |
| `list_my_voices` | Bearer API Key | Yes | List the authenticated account's saved custom voices (AI Voice Design or permitted Voice Cloning). |
| `get_balance` | Bearer API Key | Yes | Inspect remaining API credits, per-request character limits, and rate limits. |
| `generate_speech` | Bearer API Key | No | Synthesize 44.1kHz WAV or MP3 speech (`v2` Studio or `v2_acting` Acting) with optional `auto_tag`, speed/expressiveness/volume controls, and `idempotency_key`. Returns a 14-day HTTPS audio link. |
| `generate_dialogue` | Bearer API Key | No | Generate a multi-speaker dialogue (up to 20 turns) with pooled character billing, per-line URLs, and optional merged continuous WAV (`merge_audio`, `pause_ms`). |

### Authentication & Plans

- `list_voices` requires **no account or API key**.
- Generation tools (`generate_speech`, `generate_dialogue`, `list_my_voices`, `get_balance`) require a **KidVoice Premium** API key (`kv_live_...`), which can be created at https://kid-voices-ai.com/account/api-keys.
- Plans and credit details: https://kid-voices-ai.com/pricing.

---

## n8n Multi-Speaker Dialogue Workflow

Ready-to-import workflow template using built-in n8n nodes only (`Manual Trigger`, `HTTP Request`, `Set`, `IF`):

- [`examples/n8n-kidvoice-dialogue-workflow.json`](./examples/n8n-kidvoice-dialogue-workflow.json)

Includes on-canvas setup sticky notes, retry-safe `Idempotency-Key` handling, and a fallback branch when `merged_audio_url` is unavailable.

---

## Repository Contents

- [`server.json`](./server.json) — Official MCP Registry manifest (`2025-12-11/server.schema.json`)
- [`glama.json`](./glama.json) — Glama maintainer declaration
- [`examples/mcp-configs/`](./examples/mcp-configs/) — Ready-to-use client configurations for Cursor and VS Code
- [`examples/n8n-kidvoice-dialogue-workflow.json`](./examples/n8n-kidvoice-dialogue-workflow.json) — Multi-speaker dialogue n8n workflow template

## License & Service Notice

The hosted KidVoice remote MCP server and REST API at `https://kid-voices-ai.com` are proprietary services. All documentation, manifests, client configuration templates, and workflow examples in this repository are licensed under the [MIT License](./LICENSE).
