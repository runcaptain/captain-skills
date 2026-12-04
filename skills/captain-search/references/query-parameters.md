# v3 Query parameters

`POST https://api.captain.dev/v3/collections/{collection_name}/query`
Checked against docs.captain.dev and the live API on 2026-12-02.

| Field | Type | Default | Limits and notes |
| --- | --- | --- | --- |
| `query` | string | required | Natural-language or keyword text. |
| `limit` | integer | 10 | 1 to 100. `top_k` is an older alias; use `limit`. |
| `semantic_ratio` | number | 0.5 | 0 keyword only (skips query embedding, fastest), 1 semantic only. Echoed in the response. Pick the value empirically: see "How to sweep it" in the skill. |
| `rerank` | bool or object | false | Object: `enabled`, `candidate_limit` (default `limit` x 3, max 200, must be >= `limit`), `model` (`voyage-rerank-2.5` default, `voyage-rerank-3`, `gemini-2.5-flash`, `gemini-3.8-flash`). About 200 ms. The response's `rerank` field reports whether it ran and why. |
| `filter` | object | none | Top-level metadata keys, never nested under `metadata`. `$eq $ne $gt $gte $lt $lte $in $nin $and $or`. A bare value means `$eq`. Use `file_id` with `$in` to scope to documents. |
| `boost` | list | none | Up to 10 rules: `{field, eq}`, `{field, in}` (up to 50 values) or `{chunk_ids}` (up to 100), `weight` 0.2 to 5, optional `reserve`. Weights multiply when rules overlap, capped at 5. Response reports `matched`, `in_pool`, `on_page` per rule. Read `warnings`. |
| `exclude_chunk_types` | list | none | `body`, `table`, `heading`, `page_header`, `page_footer`, `footnote`, `figure`. Applied before rerank. Unlabelled chunks pass. Unknown values are rejected. |
| `max_chunks_per_document` | integer | none | Caps one document's share of results and backfills from other documents. |
| `include.document` | bool | true | Parent document object. |
| `include.metadata` | bool | true | Captain and application chunk metadata. |
| `include.document_metadata` | bool | true | Your document `custom_metadata`. |
| `include.regions` | bool | false | Layout regions with bounding boxes. |
| `include.neighboring_chunks` | bool | false | Chunk before and after each result. (Some docs pages call it `include.neighbors`; the field is `neighboring_chunks`.) |
| `include.relations` / `include.related_chunks` | bool | false | Graph relations and their chunks. Narrow with `relation_types`, `relation_direction`. |
| `include.archived` | bool | false | Include archived documents. |

Response fields worth reading every time: `warnings`, `semantic_ratio`, `rerank`, `exclude_chunk_types`, `boost`, `timing`, `query_id` (look a query up later with `GET /v2/queries/{query_id}`).

Multi-collection: `POST /v3/collections/batch-query` (1 to 10 collections, every Query field per entry, lists never merged) and `POST /v3/collections/query-all` (up to 500 collections per window, shared candidate budget).
