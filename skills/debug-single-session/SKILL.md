---
name: debug-single-session
description: |
  Debug ONE specific AI answer a user is unhappy with — the user describes what
  the bot replied and what they expected instead. Also invoked from inside the
  optimize-application skill when one session or chat request needs a closer
  look. Reads the session, its retrieved documents and tool calls, compares
  actual vs. expected answer, classifies the broken contract, and returns an
  evidence-based verdict with the lowest-layer fix.

  Triggers when user mentions:
  - "the bot answered X, but I expected Y" / "this answer is wrong"
  - a customer-reported issue with a session id or chat request id
  - "why did the bot answer ..." / "debug this session" / "diagnose this single chat request"
license: MIT
metadata:
  author: branchly-io
  version: "1.0.0"
---

## When this skill is used

1. **A user is unhappy with a concrete AI answer** and describes what they expected instead ("the bot said X, I expected Y") → debug that exact session/request: was the answer actually wrong, why, and where does the lowest-layer fix belong?
2. **Invoked from the `optimize-application` skill** when a flagged session or chat request needs a closer look → run the diagnosis below and hand the verdict back into that workflow.

Scope: establish the proven root cause of ONE request. Fix playbooks (data-source settings, crawler seeding, prompt-writing discipline, tool knobs, retrieval settings) live in `optimize-application` — this skill points into them instead of restating them.

## Gather evidence and the expectation

```
branchly_read_session_detail(session_id="...")                # whole conversation
branchly_read_chat_request_documents(chat_request_id="...")   # chunks the model was grounded on
branchly_read_chat_request_tool_calls(chat_request_id="...")  # AI-Action args + results
```

- **Write down expected vs. actual** in one sentence each — from the user's report and the session. If the expectation is unclear, ask before diagnosing.
- **Was it actually wrong?** If the bot answered correctly, a later turn already fixed it, or the question is genuinely outside scope — say so, no fix.
- **Check the flag:** if `answer_type` is wrong (`no_knowledge` when the bot answered, `outside_scope` in scope) → `branchly_update_chat_request_analytics(chat_request_id="...", answer_type="complete")` (updatable: `summary`, `tags`, `answer_type`, `sentiment`, `classification_topic_id`, `classification_intent_id`).
- **Read the whole session, not just the failing turn:** if a later turn answered the same question correctly from retrieved content, the knowledge exists — not a content gap → diagnose the failing turn: docs retrieved but unused → generation gap (output prompt); wrong tool / no relevant docs → routing or retrieval gap (routing prompt / tool config).

**Never assume content is missing until you've confirmed the retriever had nothing useful to return.**

## Classify — the broken contract

Decision tree from the session data:

| What you see | Root cause | Fix layer |
|---|---|---|
| No tool called at all | Routing failure | Routing prompt |
| Tool called, no documents returned | Retriever didn't fire | Tool config / data source |
| Documents returned, none relevant | Retrieval ranking failure | score_boost, node content, noise removal |
| Relevant docs returned, wrong answer | Prompt/reasoning failure | Output prompt |
| No relevant docs exist anywhere | Not a root cause yet — rule out the gap lookalikes first (below): answer already in the cited node? later turn of the session answered correctly? page live and crawlable? | Output prompt (generation), routing prompt / tool config (routing, retrieval), crawler seeding (discovery), or KB node (genuine gap) |

## Rule out the gap lookalikes before any content verdict

`branchly_create_node` is only correct for one of the three:

1. **Generation gap** — the cited node already contains the answer. Read the node behind the session's `vertex_id` (`branchly_read_node`) and grep its body for the exact info claimed missing (terms, names, links, file URLs). Then the fix is the output prompt or chunking, not a node.
2. **Discovery gap** — the page is live but the crawler never reached it: is the URL in the site's sitemap(s) (`robots.txt` often declares multiple — detail pages are often missing from the main `sitemap.xml`)? Linked in the server-rendered HTML the crawler seeds (pagination, lazy-loading)? In any run's `vertices_created` / `vertices_updated`? → fix the crawl seeding, not a hand-made node.
3. **Genuine content gap** — nothing on the live site and nothing in the KB. Only now: `branchly_create_node`.

## Read only the configuration the failure implicates

- **Prompts — right workflow and interface first.** QA (chat): `branchly_list_prompts(prompt_type="chat", interface_type="chat", is_active=true)` → `routing_instructions` (Prompt Persona) + `output_instructions`; SA (search-answering): `prompt_type="search_answering", interface_type="search"`. Interface types: `chat` (chat, chat_widget, voice embeds), `navigator` (search embeds), `search` (search_interface embeds), `api` (API embeds) — the wrong prompt type gives false diagnoses.
- **AI Actions:** `branchly_list_tools(active=true)` → `branchly_read_tool(tool_id="...")` for the action that fired (description, `function_arguments`, `agents`). Is the trigger condition explicitly named in the routing prompt? Is the description precise and MECE? Do routing and output contradict each other?
- **Routing vs. output:** the routing prompt (`routing_instructions`) decides which AI Action fires — zero effect on style; the output prompt (`output_instructions`) shapes the response — zero effect on routing. Misplaced instructions between them are a common misconfiguration.
- **Data source behind the cited node:** `branchly_list_data_sources()` → `type`, `start_urls`, `remove_html_elements`, `schedule`; `branchly_read_data_source_runs(data_source_id="...", limit=...)` → `vertices_created` / `vertices_updated`, failed runs; outdated nodes via `branchly_list_nodes(sort_parameters=[{"field": "updated_at", "direction": "asc"}], limit=10)`.
- **Application config:** `branchly_get_application()`.

## Verdict and hand-back

- **Fix layer:** pick the lowest layer that resolves the proven cause and apply it with the playbook in `optimize-application`: 2b noise → `remove_html_elements` · 2c causes → node text / `score_boost` · 2e tool knobs → `document_limit_default`, `retrieval_method`, `data_source_ids_filter` · 2g discovery → `start_urls` seeding · 3d prompts / AI-Action descriptions (read the active prompt first, diff-only) · 4 data-source settings.
- **Validate:** re-read the changed entity (`read_node` / `read_tool` / `list_prompts` / `list_data_sources`), check side effects, generalize to sibling nodes/tools.
- **Report / hand-back:** expected vs. actual · evidence (`chat_request_id`, cited `vertex_id` / chunk) · broken contract + root cause · the one fix (applied or recommended) · confidence (`high` / `medium` / `needs manual check`). When invoked from `optimize-application`, return exactly this verdict and continue that workflow.
- Whole-application audits (retrieval settings, data-source health sweep, AI-Action suggestions) → `optimize-application`.
