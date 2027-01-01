# claire-agents

> Automated mirror generated from [fofwisdom/claire-bible](https://github.com/fofwisdom/claire-bible) (`agent_plugins/`). Do not edit files in this repository manually; submit changes to `fofwisdom/claire-bible`.

[Antigravity GUI 가이드 (KO)](./docs/antigravity.ko.md) · [Antigravity GUI Guide (EN)](./docs/antigravity.en.md) · [Claude 가이드 (KO)](./docs/claude.ko.md) · [Claude Guide (EN)](./docs/claude.en.md) · [ChatGPT (Codex) 가이드 (KO)](./docs/chatgpt.ko.md) · [ChatGPT (Codex) Guide (EN)](./docs/chatgpt.en.md)

Official Claire Bible agent plugins for OAuth 2.1 MCP connection, direct URL/document ingest, isolated extraction, and knowledge graph queries.

## Architecture: Standalone `claire` Server + `claire` Plugin

- Register your remote Claire Bible `/mcp` endpoint once as a standalone OAuth 2.1 MCP server so Antigravity exposes `claire/<tool>` and Codex reads `mcp_servers.claire` without double prefixes. Claude discovers the Claire Bible server by its tools and works with any server name (the setup prompt uses `claire` for permission pre-approval).
- Install the **`claire`** plugin for your client to expose the unified `claire` + subcommand workflow (`claire ingest` / `claire regenerate` / `claire query` on Antigravity; `$claire ingest` / `$claire regenerate` / `$claire query` on Codex; `/claire:ingest` / `/claire:regenerate` / `/claire:query` on Claude) plus isolated extraction (`claire-extractor` / `claire:extractor`). Upgrading the plugin never overwrites your global server URL.

## Supported Agents

- **`claire`** (`antigravity`, `claire-antigravity-v0.0.29`): Antigravity plugin providing the unified claire skill (ingest, regenerate, query subcommands), isolated source extraction, and knowledge graph queries over the global claire MCP server.
- **`claire`** (`claude`, `claire-claude-v0.0.29`): Claude plugin providing /claire:ingest, /claire:regenerate, and /claire:query skills with isolated source extraction for your claire MCP server.
- **`claire`** (`codex`, `claire-codex-v0.0.29`): ChatGPT (Codex) plugin providing the unified claire skill (ingest, regenerate, query subcommands) with an isolated claire-extractor subagent for your claire MCP server.

<a id="antigravity"></a>
## Antigravity (GUI-First Setup)

- **Step-by-step guides**: [한국어 가이드](./docs/antigravity.ko.md) · [English Guide](./docs/antigravity.en.md)
- **GitHub Releases**: [Download `claire-antigravity-v0.0.29.zip`](https://github.com/fofwisdom/claire-agents/releases/latest)

1. Merge `mcpServers.claire` pointing to `https://<your-claire-bible-server>/mcp` into `~/.gemini/config/mcp_config.json` and install the plugin under `~/.gemini/config/plugins/claire` (you can copy the **Antigravity quick setup prompt** or download `mcp_config.json` from the Claire Bible MCP console page `/account/mcp` and paste the prompt into Antigravity `+ New Conversation`).
2. Open **`Customizations -> Installed -> MCP Servers`**, click **`Authenticate`** next to **`claire`**, approve `readonly` and `write` in the browser, copy the authorization code, paste it into **`Enter authorization code`**, and click **`Submit`**.
3. On first run when `Allow using this MCP tool?` (`claire/<tool>`) prompts, pick **`3 Yes, and always allow`** -> **`Submit`**.
4. Use the unified `claire` skill (`claire ingest`, `claire regenerate`, `claire query`) or pick one of the 3 starter suggested prompts (extraction mode is chosen per ingest request, so no global mode switch is needed).

<a id="claude"></a>
## Claude (Desktop App Code Mode and Claude Code)

- **Step-by-step guides**: [한국어 안내](./docs/claude.ko.md) · [English Guide](./docs/claude.en.md)

1. In the Claude desktop app (Code mode), open **Plugins -> Add -> Add marketplace**, enter **`fofwisdom/claire-agents`**, click **Sync**, and click **Add to this computer** next to **`claire`**.
2. Connect your Claire Bible MCP endpoint URL (`https://<your-claire-bible-server>/mcp`) as the user-scope server **`claire`** via `claude mcp add --transport http --scope user claire "https://<your-claire-bible-server>/mcp"` and `claude mcp login claire` (approving `readonly` and `write`). As a helper, the Claire Bible MCP console page (`/account/mcp`) provides the copyable **Claude quick setup prompt**, exact URL, and OAuth grant management. For read-only chat in the Claude desktop app, add the same `/mcp` URL as a custom connector under **Plugins** (or **Connectors** on claude.ai web / older builds).
3. Start Claude again and use `/claire:ingest` (stages URLs, files, or notes and drains pending items via the isolated extractor), `/claire:regenerate` (re-extracts from stored raw text), and `/claire:query` (searches your knowledge graph).

<a id="chatgpt"></a>
## ChatGPT (Codex App, Codex CLI, and ChatGPT Web/Desktop)

- **Step-by-step guides**: [한국어 안내](./docs/chatgpt.ko.md) · [English Guide](./docs/chatgpt.en.md)

1. **Codex app / CLI: install the plugin**: Add the marketplace **`fofwisdom/claire-agents`** in the plugin page of the Codex app (CLI: `codex plugin marketplace add fofwisdom/claire-agents`) and install **`Claire Bible`** (`claire`). The plugin holds the unified `claire` skill (`$claire ingest` / `$claire regenerate` / `$claire query`). No file download is necessary.
2. **Codex app / CLI: connect your Claire Bible server**: Open **Settings -> MCP servers -> Add server**, enter the name `claire`, choose **Streamable HTTP**, and enter your MCP endpoint URL (`https://<your-claire-bible-server>/mcp`; you can also copy it and manage OAuth grants on `/account/mcp`). Save, select **Restart**, then select **Authenticate** and approve `readonly` and `write` in the browser. In a terminal, `codex mcp add claire --url ...` -> `codex mcp login claire` gives the same result. If the server is not connected, `$claire` gives these steps in the chat.
3. **ChatGPT web / desktop chat (read-only search)**: Enable **Developer Mode** in ChatGPT connector settings, add `https://<your-claire-bible-server>/mcp` with OAuth, and **clear `Allow write access`** on the Claire Bible consent screen so only `readonly` is granted.

<details>
<summary>CLI &amp; Advanced Verification (Terminal / SHA256SUMS)</summary>

- Claude Code CLI: `claude plugin install claire --marketplace fofwisdom/claire-agents` -> `claude mcp add --transport http --scope user claire https://<your-claire-bible-server>/mcp` -> `claude mcp login claire`.
- Codex CLI: `codex plugin marketplace add fofwisdom/claire-agents` -> install `claire` -> `codex mcp add claire --url "https://<your-claire-bible-server>/mcp"` -> `codex mcp login claire`. Optional hardening: `claire-codex-v0.0.29.tar.gz` from [GitHub Releases](https://github.com/fofwisdom/claire-agents/releases/latest) holds `agents/claire-extractor.toml` (an extractor agent without the shell tool) and `rules/AGENTS.md`; see the ChatGPT guide.
- Antigravity CLI / checksum check: download `claire-antigravity-v0.0.29.tar.gz` and `SHA256SUMS` from [GitHub Releases](https://github.com/fofwisdom/claire-agents/releases/latest), run `sha256sum -c SHA256SUMS --ignore-missing`, extract into `~/.gemini/config/plugins/`, and add `mcpServers.claire` in `~/.gemini/config/mcp_config.json`.

</details>

## Server Authentication Model

This repository (`v0.0.29`) distributes static client skills, subagents, rules, and templates only. Zero server tokens or secrets are included. Every Claire Bible instance shares these bundles and authenticates dynamically over OAuth 2.1 (`PKCE S256` or `/device`).
