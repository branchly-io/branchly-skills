---
name: debug-single-session
description: |
  Debug ONE session or chat request in a branchly application: read the session
  and its grounding, classify the failure with the triage decision tree, read
  the implicated configuration, fix at the lowest layer, validate. Follows the
  same steps as optimize-application, scoped to a single request — use that
  skill for whole-application audits.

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

Same workflow as `optimize-application`, scoped to ONE session / chat request: no application-wide sweep — read the request and its grounding, read only the configuration the failure touches, fix the lowest layer. Step numbers match `optimize-application` (Step 5, AI-Action suggestions by use case, is application-wide and lives there only).

---

## Mental Model — The Three Contracts

Every branchly chatbot failure breaks exactly ONE of these contracts:

```
Content contract    → KB has accurate, clean, complete information
Retrieval contract  → Right content surfaces for right queries
Routing contract    → Bot uses the right tool for the right intent
```

**Identify which contract is broken before touching anything. Each has a different fix.**

---

## Step 1 — Triage: Classify the Failure

Read the whole session, not just the failing turn:

```
branchly_read_session_detail(session_id="...")
```

If you need the application configuration (settings, embeds): `branchly_get_application()`.

**First check:** if a later turn answers the same question correctly from retrieved content, the knowledge exists — it is not a content gap. Then diagnose the failing turn: relevant docs retrieved but not used → generation gap (output prompt); the wrong tool was chosen or no relevant docs were retrieved → routing or retrieval gap (routing prompt / tool config, see Steps 2–3).

**Decision tree from session data:**

| What you see | Root cause | Fix layer |
|---|---|---|
| No tool called at all | Routing failure | Routing prompt |
| Tool called, no documents returned | Retriever didn't fire | Tool config / data source |
| Documents returned, none relevant | Retrieval ranking failure | score_boost, node content, noise removal |
| Relevant docs returned, wrong answer | Prompt/reasoning failure | Output prompt |
| No relevant docs exist anywhere | Not a root cause yet — rule out the gap lookalikes first (2g): answer already in the cited node? later turn of the session answered correctly? page live and crawlable? | Output prompt (generation), routing prompt / tool config (routing, retrieval), crawler seeding (discovery), or KB node (genuine gap) — see 2g |

> **Never assume content is missing until you've confirmed the retriever had nothing useful to return.**

### 1b. Correct misclassified answer types

Wrong `answer_type` (e.g. `no_knowledge` when the bot actually answered, or `outside_scope` for an in-scope question):

```
branchly_update_chat_request_analytics(
  chat_request_id="...",
  answer_type="complete",
  sentiment="positive"
)
```

Fields you can update: `summary`, `tags`, `answer_type`, `sentiment`, `classification_topic_id`, `classification_intent_id`. Only provided fields are changed.

---

## Step 2 — Audit Retrieval Quality

### 2a. Check the grounding (no_knowledge misclassification)

Inspect the exact context and tool results the model was grounded on:

```
branchly_read_chat_request_documents(chat_request_id="...")
branchly_read_chat_request_tool_calls(chat_request_id="...")
```

If a `search_knowledge_base` tool was called, check what it returned. If topic-relevant content **does exist in the KB** but wasn't retrieved → **retrieval issue**, not a content gap. The cited `vertex_id` is the definitive route to the node behind a source URL.

### 2b. Check for content noise in nodes

```
branchly_read_node(node_id="...")
branchly_list_nodes(query="user's search terms", locale="de", limit=10)
```

For exact matches — names, slugs, full URLs — use quoted exact phrases. Look for: navigation menus, footer links, cookie banners, repeated header text, legal boilerplate.

**If found → fix at the crawler config level:** strip the selectors via `remove_html_elements` in the data-source settings. Prefer stable selectors (element types, IDs, semantic class/role/aria attributes) over auto-generated hashes or index-based selectors.

> ⚠️ **Settings require the full object.** `website_crawler` requires `urls` and other fields — you cannot send only `remove_html_elements`. Read `branchly_list_data_sources()` first, then `branchly_update_data_source` with the COMPLETE settings, changing only `remove_html_elements`. Cross-check with 3–5 nodes before committing, and ask the user to re-run the data source sync.

### 2c. Retrieval failure root causes

| Cause | Diagnosis | Fix |
|---|---|---|
| Term mismatch | User phrasing not in KB text | Enrich node text with user's natural language |
| Signal dilution | Right content buried in noise | Strip noise via `remove_html_elements` |
| Score competition | Irrelevant keyword-heavy pages win | Apply `score_boost` to high-value nodes |
| Chunk boundary | Answer split across two chunks | Consolidate into single node or use `parent_context` retrieval |

Find which nodes are load-bearing first: `branchly_get_top_cited_sources(time_filter="last_30_days")`. Before setting any `score_boost`, read the current node (`branchly_read_node`), then `branchly_update_node(node_id="...", score_boost=1.5)`.

### 2d. Retrieval settings recommendations

Tell the user as a recommendation (requires backend/dashboard changes, not MCP): hybrid search mode; embedding model `embedding-gemma-300m` or `multilingual-e5` for better multilingual support.

### 2e. Knowledge base tool adjustments

```
branchly_list_tools(active=true)
branchly_read_tool(tool_id="...")
```

Consider: `data_source_ids_filter` (tool searches everything, relevant content lives in one source), `document_limit_default` (15 → 20–25), `retrieval_method: "parent_context"`. Apply via `branchly_update_tool(tool_id="...", function_arguments={...})`.

### 2f. Content gap — genuine missing information

Before concluding a content gap, confirm the content truly doesn't exist:

```
branchly_list_nodes(query="the topic the user asked about", locale="de", limit=10)
```

If after all checks (including the three gap-lookalikes in 2g) the content truly doesn't exist: inform the user (*"This topic isn't covered in your knowledge base."*) and suggest a manual FAQ node.

### 2g. Before creating ANY node: rule out the three gap-lookalikes

A "missing content" report can hide three different failures, and `branchly_create_node` is only the correct fix for one of them. **First check the whole session (Step 1)** — if a later turn answered correctly from retrieved content, the knowledge exists and this is not a content gap. If the content is still in question, work through this ladder in order:

1. **Generation gap** — the bot retrieved the right node but did not surface the information. Locate the node via the session's cited documents (`branchly_read_chat_request_documents` → `vertex_id`) and read it (`branchly_read_node`). Grep the node body for the exact information the user said was missing (terms, names, links, file URLs). If it IS in the node body, this is not a content gap — fix the output prompt (e.g. a linking rule for referenced files or detail sections) or chunking instead. Creating a node here duplicates existing content.

2. **Discovery gap** — the content exists on the live site, but no node exists because the crawler cannot reach the URL. Check, in this order: Is the URL listed in the site's sitemap(s) (`robots.txt` often declares MULTIPLE sitemaps; detail pages are frequently missing from the main `sitemap.xml`)? Is it linked in the server-rendered HTML the crawler seeds (pagination, lazy-loaded listings)? Does the URL appear in any run's `vertices_created` / `vertices_updated`? Fix the crawl seeding — add the sitemap or URL to `start_urls` (`branchly_update_data_source`); a hand-made node is a band-aid.

3. **Genuine content gap** — nothing on the live site and nothing in the KB. Only now: `branchly_create_node`.

---

## Step 3 — Audit AI Actions & Prompt Alignment

> **Terminology**: branchly calls configured callable functions **"AI Actions"** in the UI and official docs. The MCP API exposes them via `branchly_list_tools` / `branchly_update_tool`.

> **Interface types**: Prompts are scoped by `interface_type` — `chat`, `navigator`, `search`, or `api`. A `chat` prompt applies to chat/chat_widget/voice embeds, a `navigator` prompt to search embeds, a `search` prompt to search_interface embeds, and an `api` prompt to API embeds. Always specify `interface_type` — reading the wrong prompt type gives false diagnoses.

### 3a. Read the AI Actions and prompts for this workflow

Determine QA (chat) vs SA (search-answering) from the session history, then:

```
branchly_list_prompts(prompt_type="chat", interface_type="chat", is_active=true)            # QA → routing_instructions + output_instructions
branchly_list_prompts(prompt_type="search_answering", interface_type="search", is_active=true)  # SA
branchly_list_tools(active=true)
branchly_read_tool(tool_id="...")   # fired action: description, function_arguments, agents
```

### 3b. Check each AI Action against the routing prompt

1. **Is the action's trigger condition explicitly named in the routing prompt?** If not → action never fires.
2. **Does the action description accurately describe when to call it?** Vague = misfires.
3. **Do routing and output instructions contradict each other?** Inconsistent behavior.

Common failure patterns: AI Action with no routing mention (never fires) · vague action description (misfires/under-fires) · prompt copy-pasted across contexts (dead instructions) · keyword CTA without action mapping · output and routing contradict each other.

### 3c. Key distinction — routing prompt (Prompt Persona) vs. output prompt

| Dashboard label | API `subtype` |
|---|---|
| **Prompt Persona** | `routing_instructions` |
| **Output Instructions** | `output_instructions` |

- **Routing prompt** (`routing_instructions`): decides which AI Action(s) to call. Has **zero effect** on response style/tone. Also used during auto-evaluation.
- **Output prompt** (`output_instructions`): generates the final response. Has **zero effect** on routing decisions.

Misplacing instructions (e.g. response formatting in the Prompt Persona) is a common misconfiguration.

### 3d. Fix AI Action descriptions and routing prompt

Make action descriptions **MECE** (mutually exclusive, collectively exhaustive):

```
branchly_update_tool(tool_id="...", description="Updated description that clearly scopes when this action fires")
```

Update the routing prompt / output prompt when triggers or formatting are missing or wrong:

```
branchly_create_prompt(type="chat", subtype="routing_instructions", interface_type="chat", prompt="<updated routing prompt text>")
branchly_create_prompt(type="chat", subtype="output_instructions", interface_type="chat", prompt="<updated output prompt text>")
```

> `create_prompt` automatically deactivates the previous active prompt of the same type/subtype/interface_type.
>
> **Required `interface_type` by prompt type**: `chat` prompts require `chat` or `api`; `search_answering` prompts require `navigator`, `search`, or `api`; `suggested_questions` and `chat_evaluation` do not require `interface_type`.
>
> **Prompt-writing discipline — before you write a rule:**
> - **Read the active prompt first** (`branchly_list_prompts` with the right `prompt_type`/`interface_type`, see 3a) and start from its full text: `create_prompt` replaces the whole prompt body — merge your change in, never send only the new rule.
> - **Diff-only:** do not restate rules the active prompt already carries (including follow-up/precedence boilerplate); add just the missing rule.
> - **One general rule for the failure class, not a special case per symptom.** Per-symptom rules bloat the prompt and rot.
> - **Keep it short** — one or two sentences.

---

## Step 4 — Data Source Health Check (the source behind the cited nodes)

### 4a. Check data source status

```
branchly_list_data_sources()
branchly_read_data_source_runs(data_source_id="...", limit=...)
```

- Settings behind retrieval and discovery failures: `type`, `urls` / `start_urls`, `remove_html_elements`, `schedule`. Full-object rule as in 2b.
- Run facts: `vertices_created` / `vertices_updated` per run (is the URL there?), failed runs, last sync time. A source without a schedule never re-syncs.

### 4b. Check for outdated nodes

```
branchly_list_nodes(sort_parameters=[{"field": "updated_at", "direction": "asc"}], limit=10)
```

Older than 3 months from dynamic sources (API, webcrawler, file upload, helpspace, custom crawler) → flag, suggest resync or manual review.

---

## Step 6 — Validate & Report

1. **Re-read** the updated entity to confirm the change landed:
   ```
   branchly_read_node(node_id="...")
   branchly_read_tool(tool_id="...")
   branchly_list_prompts(prompt_type="chat", interface_type="chat", is_active=true)
   branchly_list_data_sources()
   ```
2. **Check for side effects** — does this fix affect other nodes/tools/prompts?
3. **Generalize** — one noisy node → all nodes from the same crawler likely are; one vague action trigger → audit all actions.

Report evidence first (`chat_request_id`, cited `vertex_id` / chunk), then the root cause at the lowest layer, the one fix, and your confidence (`high` / `medium` / `needs manual check`). If the bot answered correctly, say so and recommend no fix.

---

## Fix Layer Reference

| Problem | Fix layer | Tool |
|---|---|---|
| Missing information (after the 2g checks) | Add KB node | `branchly_create_node` |
| Missing page never crawled | Crawler seeding (start_urls / sitemap) | `branchly_update_data_source` |
| Retrieval ranking | score_boost, node enrichment | `branchly_update_node` |
| Noisy indexed content | Crawler config | `branchly_update_data_source` |
| Wrong AI Action trigger | Routing prompt (Prompt Persona) | `branchly_create_prompt` (type: `chat`, interface_type: `chat`, subtype: `routing_instructions`) |
| Wrong tone/format | Output prompt | `branchly_create_prompt` (type: `chat`, interface_type: `chat`, subtype: `output_instructions`) |
| AI Action never fires | Action description + routing | `branchly_update_tool` + `branchly_create_prompt` |

**Principle: Fix the lowest layer possible. A retrieval fix shouldn't require a prompt change. A content fix shouldn't require a score boost.**

→ For whole-application audits (Step 5 AI-Action suggestions, retrieval settings, data-source health sweep) switch to the `optimize-application` skill.
