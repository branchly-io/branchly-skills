---
name: debug-single-session
description: |
  Debug ONE session or chat request in a branchly application: read the session,
  its retrieved documents and tool calls, classify the failure with the triage
  decision tree, and recommend the single lowest-layer fix. A focused abstraction
  of the optimize-application workflow — use that skill for whole-application
  audits.

  Triggers when user mentions:
  - "why did the bot answer ..." / "this answer is wrong"
  - a customer-reported issue with a session id or chat request id
  - "triage this issue" / "debug this session" / "diagnose this single chat request"
license: MIT
metadata:
  author: branchly-io
  version: "1.0.0"
---

## Debug one session or request

Start with the request itself, not the application:

1. `branchly_read_session_detail(session_id="...")` → find the turn matching the chat request (query, answer, answer_type, tags).
2. `branchly_read_chat_request_documents(chat_request_id="...")` → the chunks the model was grounded on (titles, scores, citations).
3. `branchly_read_chat_request_tool_calls(chat_request_id="...")` → AI-Action arguments and results.

Read the **whole session**, not just the failing turn: if a later turn answers the same question correctly from retrieved content, the knowledge exists — it is not a content gap. Then diagnose the failing turn: relevant docs retrieved but not used → generation gap (output prompt); wrong tool chosen or no relevant docs retrieved → routing or retrieval gap (routing prompt / tool config).

> Never assume content is missing until you've confirmed the retriever had nothing useful to return.

### Classify the failure (triage decision tree)

| What you see | Root cause | Fix layer |
|---|---|---|
| No tool called at all | Routing failure | Routing prompt |
| Tool called, no documents returned | Retriever didn't fire | Tool config / data source |
| Documents returned, none relevant | Retrieval ranking failure | score_boost, node content, noise removal |
| Relevant docs returned, wrong answer | Prompt/reasoning failure | Output prompt |
| No relevant docs exist anywhere | Not a root cause yet — rule out the gap lookalikes first: cited node body? later session turn? live page and crawl coverage? | Output prompt (generation), routing prompt / tool config (routing, retrieval), crawler seeding (discovery), KB node (genuine gap) |

### Read the implicated configuration — only what the failure touches

- **Prompts — pick the right workflow and interface first.** Determine QA (chat) vs SA (search-answering) from the session history, then:
  - QA (chat): `branchly_list_prompts(prompt_type="chat", interface_type="chat", is_active=true)` → `routing_instructions` (Prompt Persona) + `output_instructions`
  - SA: `branchly_list_prompts(prompt_type="search_answering", interface_type="search", is_active=true)`
  - Interface types: `chat` (chat, chat_widget, voice embeds), `navigator` (search embeds), `search` (search_interface embeds), `api` (API embeds). Always specify `interface_type` — reading the wrong prompt type gives false diagnoses.
- **AI Actions:** `branchly_list_tools(active=true)` → `branchly_read_tool(tool_id="...")` for the action that fired: description (trigger conditions), `function_arguments` parameters, `agents`.
- **Data sources:** `branchly_list_data_sources()` → settings (type, `start_urls`, `remove_html_elements`, schedule) and `branchly_read_data_source_runs(data_source_id="...", limit=...)` for run and vertex facts (URLs created/updated in a run).
- **Application:** `branchly_get_application()` → the application configuration.
- **Nodes:** `branchly_read_node(vertex_id)` for the nodes the request cited.

### Handling the cases

**Routing — no tool, wrong tool, vague triggers**
- The routing prompt (Prompt Persona, `routing_instructions`) must name the trigger condition; the AI Action description must be precise and **MECE** (mutually exclusive, collectively exhaustive).
- Routing prompt and output prompt don't overlap: routing decides **which AI Action fires** (zero effect on style), output controls style/format (zero effect on routing). Misplacing instructions between them is a common misconfiguration.
- Write one general rule for the failure class, not a special case per symptom.

**Retrieval — the tool fired, the grounding was wrong or empty**
- Read the tool-call arguments first: over-constrained filters, invented IDs, filters the data never maintains → fix the tool description + a routing rule.
- Root causes: term mismatch (enrich node text with the user's phrasing), signal dilution (strip noise), score competition (`score_boost` on load-bearing nodes), chunk boundary (`parent_context` retrieval / consolidate the node).
- Tool knobs via `branchly_update_tool`: `data_source_ids_filter`, `document_limit_default`, `retrieval_method`.
- Chat is one-shot per user message — a retry rule cannot fire within the same turn.

**Generation — the docs were right, the answer was not**
- Grep the cited node (`branchly_read_node` with the `vertex_id`) for the exact information claimed missing (terms, names, links, file URLs). If it is in the node body, this is not a content gap — fix the output prompt (e.g. a linking rule for referenced files or detail sections) or chunking instead. A new node would duplicate content.

**Before creating any node — rule out the three gap-lookalikes**
1. **Generation gap** — the answer already sits in the cited node (grep above).
2. **Discovery gap** — the content exists on the live site but no node exists because the crawler cannot reach the URL. Check: is the URL in the site's sitemap(s) (`robots.txt` often declares multiple sitemaps — detail pages are routinely missing from the main `sitemap.xml`)? Is it linked in the server-rendered HTML the crawler seeds (pagination and lazy-loaded listings are unreachable)? Does it appear in any run's `vertices_created` / `vertices_updated`? Fix the crawl seeding — add the sitemap or URL to `start_urls` (`branchly_update_data_source`); a hand-made node is a band-aid.
3. **Genuine content gap** — nothing on the live site and nothing in the KB. Only now: `branchly_create_node`.

**Noisy node content (signal dilution)**
- Look for navigation menus, footer links, cookie banners, repeated header text, legal boilerplate. Strip them via `remove_html_elements` in the data-source settings: settings require the complete object — read `branchly_list_data_sources()` first, then `branchly_update_data_source` with everything unchanged except that field, and cross-check 3–5 nodes before committing.

**Prompts — before you write a rule**
- Read the active prompt (`branchly_list_prompts` with the right `prompt_type` and `interface_type` — see "Read the implicated configuration" above) and start from its full text: `create_prompt` replaces the whole prompt body — merge your change in, never send only the new rule.
- Diff-only: do not restate rules the active prompt already carries.
- One general rule for the failure class, not a special case per symptom; keep it to one or two sentences.
- Use the right subtype: `routing_instructions` = Prompt Persona (which AI Action fires), `output_instructions` = Output Instructions (style/format).

**Data sources**
- Check run status and outdated nodes (older than 3 months from dynamic sources are candidates for a resync). A source without a schedule never re-syncs.

### Fix layer reference

| Problem | Fix layer | Tool |
|---|---|---|
| Missing information (after the gap-lookalike checks) | Add KB node | `branchly_create_node` |
| Missing page never crawled | Crawler seeding (start_urls / sitemap) | `branchly_update_data_source` |
| Retrieval ranking | score_boost, node enrichment | `branchly_update_node` |
| Noisy indexed content | Crawler config | `branchly_update_data_source` |
| Wrong AI Action trigger | Routing prompt (Prompt Persona) | `branchly_create_prompt` (type `chat`, interface_type `chat`, subtype `routing_instructions`) |
| Wrong tone/format | Output prompt | `branchly_create_prompt` (type `chat`, interface_type `chat`, subtype `output_instructions`) |
| AI Action never fires | Action description + routing | `branchly_update_tool` + `branchly_create_prompt` |

### Validate and report

- Re-read the updated entity to confirm the change landed: `branchly_read_node` / `branchly_read_tool` / `branchly_list_prompts` / `branchly_list_data_sources`.
- Report evidence first (`chat_request_id`, cited `vertex_id` / chunk), then the root cause at the lowest layer, the one fix, and your confidence (`high` / `medium` / `needs manual check`).
- If the bot answered correctly, say so and recommend no fix.
- For whole-application audits (retrieval settings, data-source health, AI-Action suggestions) switch to the `optimize-application` skill.
