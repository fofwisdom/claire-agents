# Claire Bible Plugin for Antigravity (`claire` v0.0.29)

Provides isolated client extraction (`claire-extractor`) and the unified `claire` skill (`claire ingest`, `claire regenerate`, `claire query`) wired to your global `claire` OAuth 2.1 MCP server (`claire-antigravity-v0.0.29.zip`). Zero tokens or server secrets are stored in this plugin.

## 1. Global `claire` MCP Server Setup & Sign In (OAuth 2.1)

This plugin works together with a standalone **`claire`** MCP entry in `~/.gemini/config/mcp_config.json`, so plugin upgrades never overwrite your server URL:

1. Place/merge `"claire": {"url": "https://<your-claire-bible-server>/mcp"}` inside `~/.gemini/config/mcp_config.json` and install `claire-antigravity-v0.0.29.zip` into `~/.gemini/config/plugins/claire` (as a helper, the Claire Bible `/account/mcp` console page provides the copyable **Antigravity quick setup prompt**, a starter `mcp_config.json` download, and OAuth grant management; do not use `/account/mcp` as the connection URL).
2. In Antigravity, open **`Customizations -> Installed -> MCP Servers`**, click **`Authenticate`** next to **`claire`**, sign in and approve both `readonly` and `write` scopes in the browser, copy the authorization code, paste it into **`Enter authorization code`**, and click **`Submit`**.

## 2. Starter Workflows & Unified `claire` Skill

This plugin exposes one unified skill (`skills/claire/SKILL.md`) with three subcommands:

- **`claire ingest`**:
  - **URL / File / Note Ingest**: Paste a URL, a local file (PDF, DOCX, ODT, MD, TXT, RST, ADOC, HTML), or a text note to save and extract it into your personal KB in one step.
  - **Pending Queue Drain**: Run `claire ingest` with no URL, file, or note (or ask to process waiting/queued items) to drain `pending` items staged from the Web UI, Telegram, or feeds through the isolated `claire-extractor` (`agents/claire-extractor.md`) subagent.
  - Examples:
    - URL ingest: `"claire ingest https://example.com/article"`
    - File or note ingest: `"claire ingest ./notes/spec.pdf"`
    - Pending queue drain: `"claire ingest"`
- **`claire regenerate`**:
  - Re-extract an existing personal KB document from its stored `raw_text` without re-fetching its source URL (`extract_stage(document_id=..., force=True)`).
  - Example: `"claire regenerate <document_id or title>"`
- **`claire query`**:
  - Discover accessible KBs (`kb_list`), search entities and relations (`entity_search`, `graph_neighbors`), inspect documents, or contribute to shared KBs (`contrib_submit`) only after explicit confirmation.
  - Example: `"claire query Fedify"`

## 3. First-Run Permission Prompts (`Allow using this MCP tool?`)

When Antigravity invokes `claire/<tool_name>` for the first time, it shows four choices:

1. **`1 Yes, allow this time`** — Allow once
2. **`2 Yes, and always allow in this conversation`** — Allow for this chat
3. **`3 Yes, and always allow`** — Always allow
4. **`4 No (tell the agent what to do instead)`** — Decline

- **Recommended choice**: Select **`3 Yes, and always allow`** -> **`Submit`** for extraction and query tools (`extract_stage`, `extract_spec`, `extract_queue`, `extract_claim`, `extract_read`, `entity_search`, `graph_neighbors`, `extract_submit`, `kb_list`) so multi-step extraction does not pause on every call. Keep **`1 Yes, allow this time`** for `claire/contrib_submit` if you want per-submit confirmation before sharing documents. Manage saved allowances anytime in **`Settings -> Permission Grants`**.

## 4. Full Step-by-Step Setup Guides

- **한국어 상세 가이드**: [`docs/antigravity.ko.md`](https://github.com/fofwisdom/claire-agents/blob/main/docs/antigravity.ko.md)
- **English Setup Guide**: [`docs/antigravity.en.md`](https://github.com/fofwisdom/claire-agents/blob/main/docs/antigravity.en.md)
