---
name: captain-eval
description: Use this skill to measure Captain retrieval quality and pick query settings from evidence. Covers building a question set, the Evaluations API, sweeping semantic_ratio and other configs, how to read recall, MRR and nDCG, slicing results by question type, and when a change needs a holdout. Use it before changing defaults, when someone asks "is search good enough", when comparing Captain with another system, or when an agent is about to run a benchmark.
license: Proprietary
metadata:
  author: captain
  version: "0.2.1"
---

# Evaluating Captain retrieval

Every tuning decision should come from a run on the user's own documents and questions. Public benchmarks tell you little about a specific corpus.

## Decide what you're measuring first

Write these down before running anything. They decide what "good" means.

- **The use case.** Fixed knowledge base, or files added during a conversation? Both, if the product has both, scored separately.
- **The question types**, as the users actually ask them. Typical slices: exact key lookups (IDs, codes, names with dates), plain-language questions, multi-part questions, exhaustive questions (totals, every row where). Tag every question with its slice.
- **The pass bar** for each slice, agreed with whoever signs off. "Right document in the top 10 for 90% of lookups" is a pass bar. "Accurate" is not.

Exhaustive questions don't belong in a retrieval eval. Ranked search returns top results by design. Test those end to end with `captain-tables`.

## Build the question set

- Real questions beat generated ones. Use logs or a list from the people who will use the product.
- To generate: sample chunks across every document, write one question per chunk in the words a user would use (not the chunk's words), and record the chunk and document it came from.
- 300 to 500 questions to make a decision. Under 100 is a smoke test.
- Include questions with no answer in the corpus, and score whether the final answer abstains.
- Don't put secrets or real patient or customer identifiers in questions. Eval questions are stored with the results.

## Run it

**Server-side (preferred for decisions).** Upload an NDJSON case set, then queue up to 8 configurations in one eval:

1. `POST /v3/collections/{c}/evals/uploads` with `filename` (`.ndjson`) and `byte_size`. PUT the bytes to the returned `upload_url` with exactly the returned headers.
2. `POST /v3/collections/{c}/evals` with an `Idempotency-Key` header, the `upload_id`, and `configs` (named v3 query bodies without `query`).
3. Poll `GET /v3/evals/{eval_id}` until `completed`, `completed_with_errors`, or `failed`.

Each line: `{"id": "q17", "query": "...", "expected_files": ["policy-2024.pdf"], "filters": {...}}`. Expected files resolve by document id, then exact filename; a name that matches zero or two documents marks that case as an error, so prefer document ids when names repeat.

Limits: 10,000 lines, 8 configs, 80,000 units, 50 MB; 20 pending and 4 running evals per organization. Per the docs, queries are free on every plan, so an eval counts toward query usage, not credits. Indexing the corpus is what costs; estimate that before uploading (see `captain-ingest`).

Custom-built agents should use this API, or the SDKs, not the hosted MCP server. Coding agents doing R&D may run the same flow over MCP (`captain_create_eval_upload`, `captain_run_eval`, `captain_get_eval_results`, or the quicker client-side `captain_eval` tool); connect with an API key as in `captain` → `references/mcp-setup.md`. The docs guide "Evaluate and tune" walks through that coding-agent path.

## What to compare

Change one thing at a time, in this order, on the same questions:

1. `{}` (the defaults)
2. `{"rerank": true}`
3. `{"rerank": {"candidate_limit": 50}}`
4. Add `"exclude_chunk_types": ["page_header", "page_footer", "footnote"]`
5. Sweep `semantic_ratio` at 0, 0.2, 0.4, 0.5, 0.6, 0.8, 1 with the best of the above. Testing only 0, 0.5 and 1 skips values that often win. See "How to sweep it" in `captain-search`.

Request settings can be tried freely; they don't touch the index. Changes to the index itself (parsing mode, metadata, relations) need a holdout: split questions by document, tune on one half, confirm once on the other.

## Read the results

- Compare configs as pairs over the questions that succeeded in every run. Failed queries are counted separately and never scored as misses.
- Look at each slice, not only the average. A setting that lifts plain-language questions can sink exact-key lookups. If slices want different values, that's one outcome of the sweep: let the agent choose `semantic_ratio` per query (see `captain-search`) instead of pinning a single number. If one value wins across the slices you care about, pin it.
- Small gaps on a few hundred questions are noise. Re-run the top two before announcing a winner.
- Read twenty misses by hand. Most failures have a cause you can name: a wrong-page chunk, a header crowding results, a table split across chunks, a question that needed every row.
- Record collection, environment, document and chunk counts, question count, config, recall@1/3/10, MRR, nDCG@10, latency p50 and p95, and failures, so the run can be repeated when the corpus or model changes.

## Report it

Lead with the pass bar and whether each slice met it. Then the chosen config as a JSON body someone can paste. Then the misses that need a product decision. Keep retrieval scores and final-answer scores in separate tables; they measure different things.
