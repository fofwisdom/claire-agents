---
name: regenerate
description: >-
  Regenerate or re-extract an existing Claire Bible document in your personal knowledge base from its stored raw text without re-fetching its source URL, via the isolated claire:extractor subagent.
argument-hint: "<document_id | title | topic>"
allowed-tools: [mcp__claire__extract_stage, mcp__claire__kb_list, mcp__claire__doc_list, Skill(claire:extract-runner)]
---

# Regenerate Existing Document From Stored Raw Text (`regenerate`)

Use this subcommand whenever the user asks to regenerate (`재생성`, `재추출`, `다시 추출`) an existing Claire Bible document from its already-stored `raw_text` without re-fetching the original URL. If the user explicitly asks to re-fetch from the remote source URL (`원문 재수집`, `재적재`), use `/claire:ingest` instead (or pass `refetch=True` when confirming).

## Claire Bible Server (do this first)

The Claire Bible tools come from the MCP server that the user connected. The name of that server is not fixed: each tool has the name `mcp__<server>__<tool>` (for example `mcp__claire__kb_list`). In this skill, a tool name without a prefix (`kb_list`, `extract_stage`) is the tool with that name on the Claire Bible server.

1. Find each connected MCP server that has both `kb_list` and `extract_stage`. Search the deferred tools too. Do not use the server name to decide.
2. If there is no such server, stop and change nothing on the server. Tell the user the MCP endpoint URL pattern directly: `https://<your-claire-bible-server>/mcp` (for example `https://claire.example.org/mcp`), and do not give `/account/mcp` as the connection URL. Give the matching setup option:
   - **Claude Code / Desktop Code mode (full ingest, regenerate, and query)**: run `claude mcp add --transport http --scope user claire "https://<your-claire-bible-server>/mcp"` and then `claude mcp login claire` (sign in and approve `readonly` and `write`). If the user wants a copyable prompt, mention that the Claire Bible MCP console page (`/account/mcp`) shows the exact server URL, quick setup prompt, and OAuth grants.
   - **Claude Desktop general chat / claude.ai web (read-only search only)**: add `https://<your-claire-bible-server>/mcp` as a custom connector under **Plugins** (`플러그인`) in the Claude desktop app (or **Connectors** / `커넥터` settings on web or older builds), and clear **Allow write access** on the consent screen.
   Then ask the user to sign in and give the request again.
3. If there is more than one such server, ask the user which server to use, by its name. Use only that server for the full request.
4. Call `kb_list` on the server. If the call fails because of sign-in or scope, stop and tell the user to sign in to the server again with write access.
5. Give the server name to `claire:extractor` together with the `document_id` (`server=<server name>`).

## Security Guardrails (`AED9` and `CT4`)

1. **Never read raw staged content in the top-level agent**: NEVER call `extract_read` directly. Stage/re-open the document via `extract_stage`, invoke `claire:extractor` (`agents/extractor.md`) inheriting the main agent's active model, and pass only `document_id`, `kb="personal"`, and the main agent's exact active processing LLM model name.
2. **Personal KB Only (`CT4`)**: Regeneration applies strictly to the authenticated user's personal knowledge base (`kb="personal"` or omitted).
3. **No Manual Purge**: Explicit regeneration (`재생성`, `재추출`) authorizes atomic replacement of prior extraction records, proposals, and orphan graph nodes on `extract_submit`. Never tell the user to manually purge in the Web UI.

## Regeneration Procedure

1. **Identify Target `document_id`**:
   - If the user provided a `document_id`, use it directly.
   - If the user identified the document by title, topic, or URL, call `doc_list(query=..., kb="personal")` to resolve the matching `document_id`. If multiple documents match, list them briefly and ask the user which one to regenerate.
2. **Re-Open Stored Raw Source**:
   - Call `extract_stage(document_id="<id>", force=True)` (keep `refetch=False` so stored `raw_text` is reused without network fetching). When the user explicitly asks for additional renditions (`concise`, `academic`), pass `renditions=["concise"]`, `["academic"]`, or both to `extract_stage(document_id="<id>", force=True, renditions=...)`.
   - If the user explicitly requested re-fetching the remote source (`원문 재수집`, `재적재`), pass `refetch=True`: `extract_stage(document_id="<id>", force=True, refetch=True)` (with `renditions=...` if requested); note that `refetch=True` marks existing additional renditions stale so unsubmitted ones are cleared on commit.
3. **Delegate Isolated Extraction**:
   - Invoke `claire:extractor` (`agents/extractor.md`) inheriting the main agent's active model and pass only `document_id`, `kb="personal"`, and the main agent's exact active processing LLM model name so it completes isolated extraction following `extract_spec` and MCP instructions.
4. **Report with the Silvercord link**: When `claire:extractor` returns a committed extraction, report the title, `document_id`, and the entity and relation counts, and give `permalink_url` of the commit result as the Silvercord link (`실버코드`) of the document, exactly as the server returned it. If `permalink_url` is absent or null, give no link and do not build an address yourself.

## Handoff to `claire:extractor` via `claire:extract-runner`

To hand a `document_id` to `claire:extractor`, call the `claire:extract-runner` skill with `document_id`, your exact active LLM model ID, and the name of the Claire Bible server (for example `<document_id> model=<active_model_id> server=<server name>`); `claire:extractor` inherits the main session model (`model: inherit`). Never read raw staged sources in the main conversation; that forked skill executes inside the isolated subagent where Claire Bible MCP tools are approved. Call the Agent tool with subagent type `claire:extractor` only when `claire:extract-runner` is not available.
