# Starting points by use case

These are starting points to test, not values to ship. Most recommendations depend on the use case. Confirm each with a sweep on the user's own questions (`captain-eval`, and the procedure in `captain-search`) before treating it as a default.

## Fixed knowledge base, plain-language questions
Policies, manuals, help centers, research libraries.
- Parse with `advanced` if there are scans, tables, or charts. Add metadata for the fields people scope by.
- Sweep `semantic_ratio` on real questions. If one value wins, pin it. Re-sweep when the corpus, embedding model, or chunking changes.
- Try rerank on, with `candidate_limit` 30 to 50, and excluding page headers, footers, and footnotes on long reports.

## Records keyed by identifiers
Patient records, claims, tickets, orders, contracts with numbers.
- Put the key in metadata at upload, and filter on it. A filter is exact; search is not.
- Sweep `semantic_ratio` by slice. Numerical and exact-key questions generally do better at a lower ratio; questions about the content generally do better turned up. If the slices want different values, expose `semantic_ratio` as a tool argument and log what the agent chose.
- For questions about specific keys, check every key came back, and search again for the missing ones (see `captain-tables`).

## Files added during a conversation
Chat uploads, nothing known in advance.
- `basic` parsing, no guessed metadata. Scope searches to the conversation's files with a `file_id` filter.
- Start at the default `semantic_ratio` with rerank on. Don't tune per file.
- If the product also has a prepared knowledge base, keep it in a separate collection and search both with batch-query.

## Large tables
Exports, claims files, price lists, anything over a few thousand rows.
- Totals, counts, rankings, and lists go to SQL or code over complete rows (`captain-tables`).
- Search handles finding the right table and single-row lookups.
- Index very large static files sparingly; keep the full table in a database.

## Mixed media
Images, audio, video, and decks live in ordinary collections. Captain uses multimodal embeddings, so there is no separate collection type for media.
- Check image chunks for missing descriptions before citing (`captain-citations`).

## Agent that searches many times
Research or investigation agents.
- Captain is the first stage: it narrows the corpus to candidates. Let the agent read, then search again for the specific missing piece.
- Cap the number of searches. Small, focused result lists (10 to 20) beat one huge one.
- Prefer metadata filters over graph hops for navigation.
