---
name: captain-tables
description: Use this skill when a question needs every matching row or document rather than the best few passages, for example totals, sums, averages, counts, rankings, "all rows where", "which is highest", comparisons across years, or lists that must be complete. Also use it for large CSV or Excel files indexed in Captain, and when a lookup must be exact (a specific record, patient, or ID). Explains how to use Captain to find the right tables, then pull complete rows into SQL or code, recover missing keys, and abstain when data is absent.
license: Proprietary
metadata:
  author: captain
  version: "0.2.0"
---

# Exhaustive answers over tables

Ranked search returns the top `limit` chunks. That is right for "what does the policy say" and wrong for "total payments to every hospital in Ohio". A list built from the top 50 chunks can look complete and still be missing rows. So split the work: Captain finds which tables and which rows matter, and code does the arithmetic over complete data.

## Which path

| The question | Path |
| --- | --- |
| One or two specific rows (a record, an ID, a named entity in a given year) | Search. Put the key in the query at `semantic_ratio` 0, or in `filter` when it's metadata. Check every requested key came back. |
| Totals, counts, averages, rankings, maximums, boundary lists, distinct values | Complete table. Pull every row, then compute. |
| A comparison across files (this year against last year) | Search each file with its explicit key, one query per file. Don't rely on one natural-language query to find both. |
| The user uploaded a spreadsheet mid-chat and asks something broad | Complete table if the file is small enough to load; otherwise search, and say the answer covers the rows found. |

How the corpus behaves decides the setup:

- **Large, fixed tables that rarely change**: load them once into SQLite, DuckDB, or the warehouse the team already uses, and give the agent a SQL or code tool. Keep Captain for finding which table and which columns to use, and for the prose documents around them.
- **Tables uploaded during a conversation**: index in Captain for search, and if the agent has a code sandbox, also load the original file there for exact arithmetic.

## Get the complete rows

Two ways, both read-only:

- **The original file**, if you have it. Simplest and exact.
- **The chunks Captain already made**: `GET /v3/collections/{c}/chunks?document_id=...&limit=500&cursor=0`, following the cursor until it runs out. Each spreadsheet chunk is a band of about 1,000 tokens of rows rendered as a markdown table with the header repeated, and carries `sheet_name`, `row_start`, `row_end`, and `columns`. Concatenate bands in `row_start` order and drop the repeated headers.

To parse a spreadsheet without storing it in a collection, `POST /v3/parse/spreadsheets` returns the same chunks for your own database.

Then compute in code, never in the model's head. Return the number together with the query or code that produced it.

## Exact lookups that must not miss

When the question names specific keys (five hospitals, three record numbers):

1. Search for each key separately at `semantic_ratio` 0.
2. Check that every key appears in the returned rows.
3. For any key that's missing, search again with just that key and the column name. Then try the default ratio once.
4. If it's still missing, say which key wasn't found. Don't fill the gap with a guess.

Retrieval on very large tables can vary slightly between identical calls, so a recovery step like this matters more than any single setting.

## Abstain when the data isn't there

If the year, file, or column the question needs is not in the corpus, the right answer is "the documents don't cover this", with what was searched. Models tend to answer anyway when given related but insufficient context; tell the agent plainly that abstaining is a correct answer.

## Watch the cost

Indexing a very large CSV is slow and spends credits in proportion to its size. A file that will only ever be queried with SQL may not need to be indexed in full. Index a representative sample plus the column descriptions so search can route to it, and keep the full table in the database.
