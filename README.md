# Captain agent skills

Skills that teach coding agents (Claude Code, Cursor, Codex and others) how to build on [Captain](https://captain.dev), the file search and retrieval API. Each skill is a folder with a `SKILL.md` in the open [Agent Skills](https://agentskills.io) format, so there is nothing to build.

## Install

```bash
# All skills
npx skills add runcaptain/captain-skills

# One skill
npx skills add runcaptain/captain-skills --skill captain-search

# Pick the agents to install into
npx skills add runcaptain/captain-skills -a claude-code -a cursor -a codex
```

## Skills

| Skill | What it does |
| --- | --- |
| [`captain`](skills/captain/SKILL.md) | Start here. Sets up the connection (REST API, SDKs, or the hosted MCP for coding agents), states the ground rules, and routes to the skill that fits the task. |
| [`captain-search`](skills/captain-search/SKILL.md) | Writing and tuning queries: `semantic_ratio`, rerank, filters, boosts, chunk-type exclusion, and giving an agent a search tool. |
| [`captain-eval`](skills/captain-eval/SKILL.md) | Measuring retrieval quality with the Evaluations API, sweeping settings, and reading recall, MRR and nDCG by question type. |
| [`captain-tables`](skills/captain-tables/SKILL.md) | Questions that need every matching row (totals, counts, rankings), exact lookups over large spreadsheets, and abstaining when data is missing. |
| [`captain-ingest`](skills/captain-ingest/SKILL.md) | Indexing files: parsing mode, metadata for filters and tenant boundaries, re-uploads, idempotency, limits, PII masking and credit estimates. |
| [`captain-citations`](skills/captain-citations/SKILL.md) | Showing sources: which fields to cite, page and region checks, images without descriptions, spreadsheet row references. |
| [`captain-sync`](skills/captain-sync/SKILL.md) | Keeping a collection in step with S3, GCS, Azure Blob, R2, Supabase Storage or Backblaze B2, including real-time events and deletes. |

## Connecting

Production agents call the REST API at `https://api.captain.dev` or the Python and TypeScript SDKs, with an API key read from `CAPTAIN_API_KEY`. Coding agents can also use the hosted MCP server at `https://mcp.captain.dev/mcp`. See [`skills/captain/references/mcp-setup.md`](skills/captain/references/mcp-setup.md).

Docs: [docs.captain.dev](https://docs.captain.dev) ([llms.txt](https://docs.captain.dev/llms.txt))
