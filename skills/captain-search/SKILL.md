---
name: captain-search
description: Use this skill when writing Captain queries, tuning search quality, or giving an agent a Captain search tool. Covers choosing semantic_ratio (the keyword-versus-semantic balance, alpha in the literature) by sweeping real use cases, rerank and candidate pools, limit, metadata filters and boosts, chunk-type exclusion, document diversity, response shaping, multi-collection search, and the search loop an agent should run. Use it when results miss obvious answers, return the wrong documents, crowd one file, or cost too many tokens, even if the user never names a parameter.
license: Proprietary
metadata:
  author: captain
  version: "0.2.2"
---

# Searching with Captain

One endpoint does the work: `POST /v3/collections/{collection}/query`. Every setting below is a field on that request, and the response echoes what was applied. Custom-built agents should call this API (or the SDKs) directly. The hosted MCP search tools are for developers' coding agents (R&D), not for production custom-built agents. MCP setup, including API-key auth, is in `captain` → `references/mcp-setup.md`.

There is no single best configuration. The right settings follow from the corpus and the questions asked of it. Start by answering three questions, then use the tables.

1. **Does the corpus change?** A fixed knowledge base you index once, or files people add during a chat?
2. **How are questions phrased?** Exact keys (IDs, codes, names, dates), plain-language questions, or a mix?
3. **What does an answer need?** The best few passages, or every matching row and document?

If the answer to 3 is "every matching row" (totals, counts, rankings, lists), stop and load `captain-tables`. Ranked search returns the top results, not all of them.

## Find it first, then restrict

Get the agent finding the right passages first, and make it cheaper after. Start with no per-document cap, a `limit` of 10 to 20, rerank over a wide pool, and the most capable model you have, then measure with `captain-eval`. From there, tighten one setting at a time (a per-document cap, a smaller `limit`, fewer searches, a cheaper model) and keep a change only if the eval shows accuracy holding. If you restrict before the agent works, the eval can't show you which answers the restriction cost.

## Choosing `semantic_ratio` (α)

`semantic_ratio` runs from 0 (keyword only, BM25) to 1 (semantic only). The default, 0.5, weighs both equally. The reliable way to pick a value is empirical: try several options across the client's real use cases and keep what works.

The direction is consistent, even when the winning number is not:

- Numerical data, exact keys, codes, IDs, and other literal strings generally do better at a lower ratio.
- Semantic or natural-language content generally does better with the ratio turned up.

Numbers in this skill (0, 0.2, 0.5, 0.8, and so on) are starting points to test, not values to ship.

### How to sweep it

1. Pick representative queries for each use case, tagged by type (exact-key or numerical lookups, plain-language questions, and any others that matter). A few dozen per type is enough to start; a decision uses the eval set in `captain-eval` (300 to 500 questions).
2. Run the same questions across a grid, for example 0, 0.2, 0.4, 0.5, 0.6, 0.8, 1, with every other setting held fixed. Testing only 0, 0.5 and 1 skips values that often win.
3. Score each slice separately (`captain-eval`: recall@1/3/10, MRR, nDCG@10). A value that lifts one slice can sink another. Don't average that away.
4. From the scores, choose one of two outcomes:
   - **Pin a value** when one setting wins across the slices you care about, and the corpus and question mix are stable. Put it in config. Re-sweep when the corpus, the embedding model, or the chunking changes.
   - **Let the agent choose** when different slices want different values. Pin a default (usually the winner on the most common slice) and expose `semantic_ratio` as a tool argument so the agent can move it per query. Log the value used on every call. Write the same starting points, clearly labelled as starting points, into the argument description.

Other practical notes:

- Exactly `0` skips embedding the query, so it is the fastest call, and it only returns chunks that contain the words. If a search at `0` finds nothing, retry once at the default before deciding the answer isn't there.
- Values strictly between 0 and 1 run both searches and cost the same time as 1.
- Files added mid-conversation, when nothing is known about them: start at the default with rerank on. Don't tune per file.
- If you can't name a failure yet, leave it at 0.5 until the sweep has something to say.

When the experiment says the agent should control the ratio, give it plain starting points to try, not a number line to memorize:

- Exact identifier (record number, code, SKU, quoted phrase, a name plus a date): start at `0`.
- A key mixed with context: start lower (try around `0.2`) and let the eval confirm.
- A plain-language question: start at the pinned default.
- The user describes an idea in words the documents probably don't use: start higher (try around `0.8`).

## The other settings

**`limit`** (1 to 100, default 10): how many chunks come back. For an agent that reads results, 10 to 20 is usually right. Raise it for broad questions where the answer is spread across many documents. More results mean more tokens.

**`rerank`**: a second model re-scores a wider pool and keeps the best `limit`. `true` uses a pool of `limit` x 3. Use the object form to widen it: `{"candidate_limit": 50}` (max 200, at least `limit`). Adds roughly 200 ms. Rerank helps most when the right chunk is retrieved but ranked low. It cannot rescue a chunk that never reached the pool, and on some corpora it makes things worse, so measure it like anything else. The response's `rerank` field reports whether it ran and why.

**`filter`**: restricts which documents are eligible. Keys are your top-level metadata fields; operators are `$eq $ne $gt $gte $lt $lte $in $nin $and $or`. Scope a search to known files with `{"file_id": {"$in": [...]}}`. A filter is a hard guarantee; use it for tenant, patient, or permission boundaries, never a boost.

**`boost`**: favours chunks carrying certain metadata without excluding the rest. Up to 10 rules, `weight` 0.2 to 5. Use it when the right chunk doesn't share the query's wording (a reviewed answer, the current policy version). Start at 2; go to 3 to 5 when the candidate pool is small or the tagged chunks rank deep. Check `boost[].in_pool` and `on_page` in the response to see whether it reached anything, and read any `warnings`.

**`exclude_chunk_types`**: drops layout roles before ranking: `page_header`, `page_footer`, `footnote`, `heading`, `table`, `figure`, `body`. `["page_header", "page_footer", "footnote"]` is a good default for long reports where running headers crowd results. Chunks without a label always pass.

**`max_chunks_per_document`**: caps how many results one file can take. It's off by default. Leave it off until results show one file pushing out other sources the question needs. Long contracts, manuals and policies often hold several relevant sections, and a cap drops all but the first few. If you add one, run the eval again and keep it only if accuracy holds.

**`include`**: decides what comes back with each chunk. `document` and `metadata` are on by default. Turn on `neighboring_chunks` when an answer runs across a chunk boundary, `regions` when you need page boxes for citations, `relations` and `related_chunks` only when the collection has relations you rely on. Everything you turn on is tokens the agent has to read.

## Giving an agent the search tool

Expose the query API as a tool and make the useful parameters tool arguments. The agent then decides per call. A good tool:

- Takes `query`, `semantic_ratio`, `limit`, `filter`, and `exclude_chunk_types` as arguments. Write the starting points from the sweep, clearly labelled as starting points, into the `semantic_ratio` description.
- Pins what the agent shouldn't change (collection names it may not see, rerank model, tenant filter) in your code, not in the prompt.
- Returns short results: chunk text, document name, page, and the ids needed for a follow-up. Drop fields the agent never uses.
- Says what to do next when a call returns nothing ("no chunks matched; retry at the default semantic_ratio, or remove the date filter").

A ready-to-adapt definition is in `references/agent-tool.md`. Read it when you are writing the tool.

## A search loop that works

1. Rewrite the user's message into a standalone query. Resolve "it" and "that one" from the conversation.
2. Pull out exact keys (IDs, codes, dates). If there are any, start with them at a low `semantic_ratio` (try `0`), or put them in `filter` when they are metadata.
3. Run the main query at the pinned default, with rerank on if the sweep kept it.
4. Read the results. If the answer is incomplete, search again for the specific missing piece, not the whole question again.
5. Stop when the evidence answers the question, or after a fixed number of searches (5 is a sane cap). If the evidence still isn't there, say so. Don't answer from memory.

For several collections at once use `POST /v3/collections/batch-query` (1 to 10 collections, each entry counts as one query). Each collection keeps its own ranked list, and scores from different collections are not comparable, so don't merge lists by score. `POST /v3/collections/query-all` searches up to 500 collections but shares one candidate budget, so recall per collection drops as their number grows. Name the collections when you can.

## When results look wrong

| Symptom | Try first |
| --- | --- |
| An exact ID or code is in the corpus but not in results | Try `semantic_ratio` 0, or filter on the field if it is metadata |
| Results contain the words but don't answer the question | Try a higher `semantic_ratio` (step of 0.2); turn rerank on |
| Right document, wrong passage | `include.neighboring_chunks`; check the chunk boundaries |
| One file fills every slot and the answer needs other sources | Raise `limit` first; then try `max_chunks_per_document` 2 or 3 and check accuracy holds |
| Headers, footers, footnotes everywhere | `exclude_chunk_types` |
| Right answer sits at rank 30 | `rerank: {"candidate_limit": 50}` or more |
| Same query returns slightly different chunks | Seen on very large tables. Don't build exhaustive answers on a single search; see `captain-tables` |
| Nothing works | Run `captain-eval` before changing more settings |

Every parameter and its limits: `references/query-parameters.md`.
