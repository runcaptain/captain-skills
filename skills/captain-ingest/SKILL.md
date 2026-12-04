---
name: captain-ingest
description: Use this skill when putting files into Captain or changing what is indexed. Covers choosing basic, advanced, or auto parsing, attaching metadata for filters and tenant boundaries, stable document ids, re-uploads and duplicates, retries with idempotency keys, size limits, PII masking, credit estimates, and patching metadata after indexing. Use it before any bulk upload, when a collection is being designed, or when search needs a filter that the documents don't carry yet.
license: Proprietary
metadata:
  author: captain
  version: "0.2.0"
---

# Indexing files into Captain

Indexing decisions are the expensive, slow-to-undo part. Search settings can change on every request; parsing and metadata stay until you re-index. Settle three things before the first bulk upload: how files are parsed, what metadata they carry, and how you will recognise a file you've seen before.

## Parsing mode

| Content | `processing_type` |
| --- | --- |
| Knowledge base indexed ahead of time, with scans, tables, charts, or forms | `advanced` (vision pass: handwriting, faded cells, nested headers, figure descriptions). 2.5 credits per page. |
| Files a user drops into a chat, mostly clean digital text | `basic` (layout-aware parse, OCR on scanned regions). 1 credit per page. |
| A mixed pile you can't sort by hand | `auto` (Captain inspects each PDF or DOCX and uses advanced only where it needs to). |

`processing_type` is required on cloud-storage index requests (`/index/s3`, `/gcs`, `/azure`, `/r2`, and the others) and defaults to `basic` on direct multipart uploads. A product that has both a prepared knowledge base and chat uploads can keep them in two collections, parsed differently, and search both with batch-query.

## Metadata

Metadata is what turns "search everything" into "search this patient's records from 2024". Whether to invest in it depends on the corpus:

- **Prepared knowledge base**: worth doing at upload. Add the fields people filter or scope by: tenant or customer, document type, date or year, source system, and for records, the record or patient key.
- **Chat uploads of unknown files**: don't try to guess metadata. Search works well without it. Scope to the conversation's files with a `file_id` filter instead.
- **Somewhere between**: index now, then patch metadata later with the document metadata endpoints once you know which fields matter.

Rules that save trouble:

- Use `file_metadata` (one object per file, by position) when files in one request need different values; `custom_metadata` applies one object to every file.
- Keep each field's type consistent across documents. A year stored as `2024` on one file and `"2024"` on another won't filter together.
- Anything that must never cross a boundary (tenant, customer, permission group) goes in metadata and is enforced with `filter` in your code, not left to the model.
- Prefer metadata filters over graph relations for navigation. A filter is one query; graph hops cost time and tokens.

## Recognising files you've seen

- Store the `document_id` Captain returns. It stays the same across re-indexes. `version_id` changes each time.
- `skip_existing` (default `true`) skips a file with the same name and the same content. Same name with different content becomes a second document, not a replacement.
- To replace a file in place, send `overwrite_existing: true` (the old version keeps serving until the new one is ready), or, when several documents share a name, `replace_document_ids` with `skip_existing: false`.
- Send an `Idempotency-Key` (a UUID) on uploads you might retry. A retry with the same key returns the first response instead of starting a second job.
- Batch writes (up to 100 items per request) are not atomic. Check each item's status.

## Limits

- Direct multipart upload: 100 MB per file, 20 files per request. Raw text: 10 MB. Dashboard and presigned uploads: 500 MB. Cloud connectors read from the source with no upload limit; per-type indexing limits still apply.
- `429` means the organization is at its limit of running indexing jobs. Wait for `Retry-After`.
- Poll the job until it reaches a final status. A job can finish `completed_with_errors`; read which files failed.

## Cost

Estimate before a bulk run and say the number: pages x 1 credit (basic) or 2.5 (advanced), audio 5 credits a minute, video 20 a minute, text 0.5 credits per 3,000 characters. Very large spreadsheets are the usual surprise. A job's `credits.remaining` of exactly `-1` is a placeholder (unlimited plan, or the billing service couldn't be reached), not a balance; any other negative number is overage. Check the dashboard before assuming you've run out.

## PII

`mask_pii: true` masks detected personal data before anything is embedded or stored, including OCR text in images. Audio is not masked: with `mask_pii` on, audio files are skipped. Add `pii_fields` for your own identifiers (record numbers, member ids) and `pii_instructions` for what may stay readable. Masked text is classified by a hosted model, so confirm that data flow fits your compliance requirements before turning it on for regulated data. A file that can't be masked fails to index rather than being stored unmasked.
