---
name: debug-single-session
description: |
  Triage ONE customer-reported chat answer in a branchly application: read the
  failing session and request, classify the failure (routing, generation,
  retrieval, coverage, content), verify the evidence before recommending, and
  propose the single lowest-layer fix — with exact wording when it is a prompt
  rule, a data-source change, or a KB node.

  Triggers when user mentions:
  - "why did the bot answer ..." / "this answer is wrong"
  - a customer-reported issue with a session id or chat request id
  - "triage this issue" / "diagnose this single chat request"
license: MIT
metadata:
  author: branchly-io
  version: "1.0.0"
---

## Single-session triage workflow

Goal: diagnose why ONE chat request was wrong and recommend ONE fix at the lowest possible layer. Do not audit the whole application — if the failure reveals an app-wide pattern, say so and hand off to `optimize-application`.

### 1. Read the session — the whole session

- `branchly_read_session_detail(session_id=...)` → locate the failing turn by `chat_request_id`, then read the turns around it.
- `branchly_read_chat_request_documents(chat_request_id=...)` → retrieved chunks, scores, citations.
- `branchly_read_chat_request_tool_calls(chat_request_id=...)` → AI-action arguments and responses.

**Check the later turns.** If a later turn answers the same question correctly from retrieved content, the knowledge exists — this is NOT a content gap. Then diagnose the FAILING turn:
- relevant docs were retrieved but not used → generation gap → output prompt
- the wrong tool was chosen, or no relevant docs were retrieved → routing gap → routing prompt

### 2. Classify the failure

| Symptom | Failure | Fix layer |
|---|---|---|
| No tool called at all | Routing | Routing prompt |
| Tool called, no documents returned | Wrong tool / tool config | Tool config or routing prompt |
| Documents returned, none relevant | Retrieval ranking | score_boost / node content |
| Relevant docs returned, wrong answer | Generation | Output prompt |
| Answer is in a cited node but was not surfaced | Generation | Output prompt (linking rule) |

**Before concluding "no relevant docs exist anywhere", rule out the three gap lookalikes:**

1. **Generation gap** — read the node the failing request cited (`vertex_id` from the chat request documents → `branchly_read_node`) and grep its body for the exact terms, names or links claimed missing. If they are there, it is not a content gap — propose an output-prompt rule (e.g. surface the listed documents/sections) or chunking.
2. **Discovery gap** — the content exists on the live site but no node exists: the page is not in any data source's `start_urls` / sitemap (read the data source settings; fetch the live URL and the site's `robots.txt` / entity sitemaps when a fetch tool is available). Fix by seeding the URL into the data source that covers that host/class (`branchly_update_data_source`) — an operator's tariff page belongs to the tariff source, not the main site source.
3. **Content gap** — the content truly does not exist anywhere: only now propose a KB node (`branchly_create_node`) with the exact verified text.

### 3. Check the active prompt before proposing a rule

Read the active prompt with `branchly_list_prompts(...)` — for chat: `routing_instructions` / `output_instructions`; for search-answering: `search_answering`. Then:

- The rule may already be there → state that it is present (verified, no change).
- When proposing a rule: start from the full active prompt text and merge your change in (creating a prompt replaces the whole body); be **diff-only** — do not restate rules that are already there; write **one general rule for the failure class** instead of a special case per symptom; keep it to one or two sentences.

### 4. Output

- **Evidence first:** the `chat_request_id`, the `vertex_id` / chunk (or data-source / run entry) that proves or disproves the claim.
- **Root cause** at the lowest layer: generation, routing, retrieval, coverage, content, or platform.
- **The single recommended fix** — exact text for a prompt rule, exact settings change for a data source, or a node title + full text.
- If the bot answered correctly, say so and recommend no fix.
- State your confidence per verdict: `high` / `medium` / `needs manual check`.
