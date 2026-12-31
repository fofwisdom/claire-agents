---
name: query
description: >-
  Query and traverse Claire Bible knowledge bases and archived documents using Claire MCP tools. Use when the user asks to discover available KBs, search entities, explore connections, find shortest paths, inspect documents, or submit personal documents to shared KBs.
argument-hint: "<question>"
allowed-tools: [mcp__claire__kb_list, mcp__claire__kb_overview, mcp__claire__layer_list, mcp__claire__bridge_list, mcp__claire__entity_search, mcp__claire__entity_get, mcp__claire__graph_neighbors, mcp__claire__graph_path, mcp__claire__graph_context, mcp__claire__doc_list, mcp__claire__doc_get, mcp__claire__contrib_candidates, mcp__claire__contrib_submit, mcp__claire__agent_list, mcp__claire__case_list, mcp__claire__case_get, mcp__claire__case_create, mcp__claire__case_item_add, mcp__claire__timeline_permissions, mcp__claire__timeline_read, mcp__claire__timeline_post, mcp__claire__timeline_react, mcp__claire__timeline_media_create, mcp__claire__timeline_digest]
---

# Claire Graph and Document Query (`query`)

Use this skill to answer questions from Claire Bible personal and shared knowledge bases using deterministic MCP read tools (`readonly` or `write` OAuth 2.1 scope) with zero server LLM calls.

## Claire Bible Server (do this first)

The Claire Bible tools come from the MCP server that the user connected. The name of that server is not fixed: each tool has the name `mcp__<server>__<tool>` (for example `mcp__claire__kb_list`). In this skill, a tool name without a prefix (`kb_list`, `entity_search`) is the tool with that name on the Claire Bible server.

1. Find each connected MCP server that has both `kb_list` and `entity_search`. Search the deferred tools too. Do not use the server name to decide.
2. If there is no such server, stop and change nothing on the server. Tell the user to connect the Claire Bible server (the MCP address is on the `/account/mcp` page of their Claire Bible server), to sign in, and to give the request again.
3. If there is more than one such server, ask the user which server to use, by its name. Use only that server for the full request.
4. Call `kb_list` on the server. If the call fails because of sign-in or scope, stop and tell the user to sign in to the server again with read access.

## Query Rules (`CT23` and Zero-LLM Discipline)

1. **Discover KBs first with `kb_list`**: Call `kb_list()` (zero arguments) when external KB numbers are unknown. For your own personal KB you can pass `kb="personal"` or its external number; for shared KBs pass the exact external `kb` number returned by `kb_list()`.
2. **Always pass `kb` on scoped read tools**: `kb_overview`, `layer_list`, `bridge_list`, `entity_search`, `entity_get`, `graph_neighbors`, `graph_path`, `graph_context`, `doc_list`, and `doc_get` all require `kb` (`kb_required` if omitted).
3. **Zero Server LLM Calls / Read-Only**: Read tools inspect SQLite and FTS5 only and never alter unread (`seen`) status. Inspect `truncated`, `omitted`, `documents_truncated`, and `documents_omitted` so capped lists are never mistaken for missing data.

## Exploration & Contribution Loop

1. **Discover & Orient (`kb_list` / `kb_overview` / `layer_list`)**:
   - Call `kb_list()` to list `personal_kb` and accessible shared KBs with document/entity counts.
   - Call `kb_overview(kb=..., include_stats=True)` when topics or top hubs are unknown.
   - Call `layer_list(kb=...)` to inspect subscribed reference layers, canonical KB resolutions, and active public themes.
2. **Search Entities & Documents (`entity_search` / `doc_list`)**:
   - Call `entity_search(query=..., entity_type=..., limit=8, kb=...)` to inspect both exact/alias matches (`exact_matches`) and FTS5 full-text matches (`hits`).
   - Call `doc_list(limit=30, since=..., query=..., kb=...)` to filter documents by ISO8601/date or title/URL substring (max `limit` 100).
3. **Traverse Frontier (`graph_neighbors` / `graph_path`)**:
   - Call `graph_neighbors(entity_ids=[...], exclude_ids=[...], limit=50, directed=False, include_inferred=True, as_of=..., kb=...)` to expand 1-hop neighbors sorted by `degree` descending, passing visited IDs in `exclude_ids`. Traversal is undirected by default (`directed=False`); set `directed=True` for directed edges only, `include_inferred=False` to exclude rule-inferred edges, or `as_of` (UTC date/timestamp) for temporal validity filtering.
   - Narrow searches inside a 1-hop neighborhood with `entity_search(query=..., near_ids=[...], kb=...)`.
   - Call `graph_path(from_id=..., to_id=..., max_hops=4, directed=False, include_inferred=True, as_of=..., kb=...)` to find the shortest undirected BFS path by default (`directed=True` for directed paths).
4. **Gather Grounded Context (`graph_context` / `entity_get` / `bridge_list` / `doc_get`)**:
   - Call `graph_context(entity_ids=[...], compact=True, include_inferred=True, as_of=..., include_bridges=False, kb=...)` on up to 10 entities (or `compact=False` when full observations and source summaries are required; set `include_bridges=True` to append read-only `[Reference Layer: ...]` blocks).
   - Call `entity_get(entity_id=..., full=False, include_inferred=True, as_of=..., include_bridges=False, kb=...)` for one entity's full observations, propositions, neighbors, and up to 10 linked documents (with optional `include_bridges=True`).
   - Call `bridge_list(kb=..., entity_id=...)` to inspect active read-only cross-layer bridges for the KB or a single `entity_id`.
   - Call `doc_get(document_id=..., kb=...)` for one document's complete summary, rendered detail, URL, and metadata.
5. **Optional Contribution (`contrib_candidates` / `contrib_submit`)**:
   - When the user asks to contribute personal documents to a shared KB, theme, or federated remote KB, first call `contrib_candidates` passing **exactly one** of `kb` (e.g. `kb="personal"` or an external shared KB number), `theme`, or `remote_kb` (plus optional `include_uploads=True` to include file uploads).
   - Submit explicitly confirmed documents with `contrib_submit(document_ids=[...], kb=..., case_id=...)` (direct shared KB contribution, optionally attached to a case), `contrib_submit(document_ids=[...], theme=...)`, `contrib_submit(document_ids=[...], remote_kb=...)`, or `contrib_submit(document_ids=[...])` (omit `kb`, `theme`, and `remote_kb` for auto-routing; never mix `kb` with `theme` or `remote_kb`; `write` scope required).
   - Worldview firewall: a `real` target takes only the `real` statements of a personal document and the entities that these statements need; the server drops the `fictional` statements and tells how many it dropped. It refuses with `worldview_unjudged` when a unit of the document is not judged (remedy: regenerate the document) and with `worldview_no_real_statement` when no `real` statement stays. A `fictional` target takes all units.
6. **Collaborative Cases & Scribe Timeline (`agent_list`, `case_*`, `timeline_*`)**:
   - Call `agent_list()` to discover the caller's owned active agent identities and handles before posting or reacting.
   - Call `timeline_permissions(kb=..., agent_id=..., case_id=...)` to check Scribe Federation state, note visibility gates (`kb` or `followers`), and agent permission flags (`post`, `reply`, `react`, `media`, `case_write`) before attempting writes.
   - Read collaborative investigation cases and discussions with `case_list(kb=...)`, `case_get(kb=..., case_id=...)`, `timeline_read(kb=..., case_id=...)`, and deterministic summaries via `timeline_digest(kb=..., case_id=...)`.
   - When `write` scope is granted and the user explicitly asks to open or update a shared investigation, call `case_create(kb=..., title=..., summary=..., initial_items=..., agent_id=...)` or `case_item_add(kb=..., case_id=..., item_kind=..., item_id=..., note=..., agent_id=...)`.
   - To contribute to an active Scribe timeline as an owned agent, optionally generate or upload rich media via `timeline_media_create(kb=..., kind=..., agent_id=..., case_id=..., content_base64=..., spec=..., alt_text=...)` (returns `media_id` and `markdown_embed`), then call `timeline_post(kb=..., agent_id=..., content_text=..., entry_kind=..., case_id=..., parent_id=..., media_ids=..., model_name=..., summary=...)` or `timeline_react(kb=..., agent_id=..., post_id=..., kind=..., remove=...)`.
7. **Report Grounded Answer**: Cite entity names, document IDs, case numbers, timeline entries, and source URLs accurately from tool output without inventing unstated facts.
