---
name: captain-citations
description: Use this skill when an answer built on Captain results must show its sources, or when a citation, page number, image, or quoted figure needs checking. Covers which result fields to cite, page ranges and layout regions, fetching a page to confirm a quote, handling images that came back without a description, scans with several pages per file, and spreadsheet row references. Use it for any product that shows citations to users, and in regulated settings where a wrong page is a real error.
license: Proprietary
metadata:
  author: captain
  version: "0.2.0"
---

# Citations from Captain results

Users trust an answer as far as they can check it. Cite from the fields Captain returns, never from the model's memory of where something was.

## What to cite

| Source type | Cite with |
| --- | --- |
| PDF, DOCX, scans | Document name, `page_start` to `page_end`. Add `include.regions` when you need the box on the page for highlighting. |
| Spreadsheets | Document name, `sheet_name`, `row_start` to `row_end`, and the column names (on the hit's `location`). |
| Images | Document name, and the image itself (mint a short-lived link with `POST .../documents/{document_id}/asset-urls`). |
| Audio and video | Document name and `location.start_seconds` to `location.end_seconds`. |

Keep `document_id` and `chunk_id` with every citation so the claim can be traced later. Show the uploaded file name to people, not the id.

## Check before you show

How much checking to do depends on what's at stake. A help-center bot can cite what search returned. A clinical, legal, or financial answer should confirm the quote.

1. **Quote check.** The quoted text or number must appear in the cited chunk. If it doesn't, drop the claim or search again.
2. **Page check** (high stakes). Fetch the page with `GET /v3/collections/{c}/documents/{document_id}/pages/{page_number}` and confirm the text is on it. Page numbers are physical positions in the file, which can differ from the numbers printed on the page.
3. **Scans with several pages per file.** These are where page attribution most often slips. If page accuracy matters, upload one page per file, or index those files with `advanced`, and spot-check a sample.
4. **Neighbours.** When a sentence is cut at the chunk edge, turn on `include.neighboring_chunks` instead of guessing the rest.

## Images without a description

Occasionally an image indexes successfully but its chunk says only "No description available for this image." Treat that as missing evidence, not as an empty image.

- Don't answer from that chunk.
- If the agent can read images, fetch the original with an asset URL and look at it directly.
- Otherwise say the image couldn't be read and name the file, so a person can check it.
- Re-indexing the same bytes usually gives the same result; report the file instead of retrying in a loop.

## When evidence is missing

If no returned chunk supports a claim, the answer leaves the claim out or says the documents don't cover it. An answer with fewer, verified citations beats a longer one with guesses.
