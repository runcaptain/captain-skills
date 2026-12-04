---
name: captain
description: Use this skill whenever a task touches Captain (captain.dev), the file search and retrieval API, or Sync. It sets up the connection, states the ground rules, and points to the right Captain skill for searching, evaluating, indexing, table questions, citations, or keeping a bucket in sync. Use it even when the user only says "our search", "the knowledge base", or "the RAG tool" and the project already calls Captain.
license: Proprietary
metadata:
  author: captain
  version: "0.2.1"
  docs: https://docs.captain.dev/llms.txt
---

# Captain

Captain indexes files (PDFs, scans, spreadsheets, images, audio, video, email, text) into collections and answers search requests over them. Collections are just collections: the same collection can hold any mix of those files. Your agent calls one query endpoint with a handful of parameters. This skill gets the connection working and sends you to the skill that fits the job.

## Pick the right skill

| The task is about | Load |
| --- | --- |
| Writing or tuning queries, or giving an agent a search tool | `captain-search` |
| Measuring retrieval quality, comparing settings, picking defaults | `captain-eval` |
| Totals, counts, rankings, "every row where", or other questions over a whole table | `captain-tables` |
| Uploading files, choosing a parsing mode, adding metadata, re-indexing | `captain-ingest` |
| Showing sources, page numbers, images, or checking a citation is right | `captain-citations` |
| Keeping S3, GCS, Azure, R2, Supabase, or B2 in step with a collection | `captain-sync` |

Several can apply at once. Load the ones you need before you start, not halfway through.

If the repo has a `captain.local.md`, read it first. It holds this team's collection names, tuned settings, and required filters, and it overrides the defaults in these skills.

## Connect

How you connect depends on who is calling Captain.

**A custom-built agent in your product** (search, eval, or chat agents in production) should use the REST API at `https://api.captain.dev`, or the Python and TypeScript SDKs, with an API key from the dashboard. Keys are scoped to one environment. Read the key from `CAPTAIN_API_KEY`. These skills describe that API.

**A developer's coding agent** (Claude Code, Cursor, Codex) can use the hosted MCP server at `https://mcp.captain.dev/mcp` to search Captain collections directly. That is useful for R&D. It is not the path for production custom-built agents.

The hosted MCP authenticates with a Bearer API key (no browser) or with browser OAuth. Prefer the API key: add `Authorization: Bearer cap_...` to the MCP config. Concrete Claude Code and Cursor snippets, plus the OAuth alternative, are in `references/mcp-setup.md`. Read that file when connecting a coding agent over MCP. Never print or commit the key.

## Ground rules

- Read before you write. List collections and documents first. Never delete, overwrite (PUT), or re-index a collection the user did not name.
- Never print, log, or commit an API key. Read it from the environment (`CAPTAIN_API_KEY`).
- Indexing spends credits (per page for documents, per minute for audio and video). Before a large upload or a big evaluation, estimate the cost, say it, and wait for a yes.
- Search is candidate generation. Captain narrows a large corpus to the chunks worth reading. Let the agent reason over those, and bring in other tools (SQL, code, a second search) when the question needs them.
- Most settings depend on the use case. Before you tune anything, write down three facts: does the corpus change, how do people phrase their questions, and does the answer need every matching row or just the best few. The other skills use those three facts. `references/use-case-profiles.md` has starting points for common cases; read it when setting up a new collection or agent. Confirm any starting point with a sweep on the user's own questions (`captain-eval`) before treating it as a default.
- When the docs and the API disagree, trust the API response. Every query response echoes what it applied (`semantic_ratio`, `exclude_chunk_types`, `boost` with match counts, `rerank`) and lists `warnings`. Read them.

## When something fails

- `401` or `403`: wrong key or wrong environment. Check which environment the key belongs to.
- `412` when creating a sync: the target environment has no API key yet. Create one there first.
- `422` on a cloud-storage index request: usually a missing `processing_type`, which is required there. See `captain-ingest`.
- `429` on indexing: the organization is at its limit of running jobs. Wait for the `Retry-After` seconds, then retry once.
- Empty or thin results: see "When results look wrong" in `captain-search` before changing the corpus.

Full docs index for agents: `https://docs.captain.dev/llms.txt`. Each docs page starts with an "Agent Quick Reference" section; read that first.
