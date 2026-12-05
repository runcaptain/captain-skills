# A Captain search tool for your agent

Adapt this to your framework. The descriptions are the part the model reads, so keep the decision rules in them.

```json
{
  "name": "search_documents",
  "description": "Search the indexed documents and return the most relevant passages with their source and page. Call it again with a narrower query when the first results don't fully answer the question. Returns at most `limit` passages, never every match: for totals, counts, or 'all rows where' questions use the table tool instead.",
  "input_schema": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "A standalone search query. Resolve pronouns from the conversation. Keep exact identifiers exactly as written."
      },
      "semantic_ratio": {
        "type": "number",
        "minimum": 0,
        "maximum": 1,
        "description": "Keyword (0) versus meaning (1). These are starting points to try, not fixed rules. Exact identifiers, codes, names with dates, or quoted phrases: start at 0. A key with some context: start lower (try around 0.2). Leave unset for ordinary questions (the pinned default). When the user describes an idea in their own words: start higher (try around 0.8). If 0 returns nothing, retry once without it."
      },
      "limit": {
        "type": "integer",
        "minimum": 1,
        "maximum": 30,
        "description": "Passages to return. Default 10. Use 20-30 only for broad questions that need many sources."
      },
      "document_ids": {
        "type": "array",
        "items": {"type": "string"},
        "description": "Restrict the search to these documents, for example files the user attached in this conversation."
      },
      "exclude": {
        "type": "array",
        "items": {"enum": ["page_header", "page_footer", "footnote", "heading", "table", "figure"]},
        "description": "Layout parts to leave out. page_header, page_footer and footnote are usually noise in long reports."
      }
    },
    "required": ["query"]
  }
}
```

The handler builds the Captain request. Things the model should never decide live here:

```python
def search_documents(args, ctx):
    body = {
        "query": args["query"],
        "limit": args.get("limit", 10),
        "rerank": {"candidate_limit": 50},
        # No per-document cap to start. Add "max_chunks_per_document" only after an eval
        # shows one file crowding out sources the question needs.
        "include": {"document": True, "metadata": False, "neighboring_chunks": False},
    }
    if "semantic_ratio" in args:
        body["semantic_ratio"] = args["semantic_ratio"]
    if args.get("exclude"):
        body["exclude_chunk_types"] = args["exclude"]

    # Hard boundaries come from the session, not the model.
    clauses = [{"tenant_id": ctx.tenant_id}]
    if args.get("document_ids"):
        clauses.append({"file_id": {"$in": args["document_ids"]}})
    body["filter"] = clauses[0] if len(clauses) == 1 else {"$and": clauses}

    resp = captain.query(ctx.collection, body)
    log_query(ctx, body, resp["semantic_ratio"], resp.get("warnings"))
    if not resp["results"]:
        return {"results": [], "hint": "No passages matched. Retry with a broader query, or without semantic_ratio, before concluding the documents don't cover this."}
    return {"results": [shorten(r) for r in resp["results"]]}
```

`shorten` should keep the chunk text, document name, page range, `document_id`, and `chunk_id`, and drop the rest. Names beat opaque ids for the model; keep ids only for follow-up calls.

Notes:
- `tenant_id` stands in for whatever field marks your boundary. Set it as metadata at upload (see `captain-ingest`).
- Cap `limit` in the schema below Captain's 100. Long result lists push the important passages into the middle of the context, where models read them least well.
- Log the `semantic_ratio` the response reports. Misrouted queries are easy to find later that way.
