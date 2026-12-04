---
name: captain-sync
description: Use this skill to keep a Captain collection in step with cloud storage (AWS S3, Google Cloud Storage, Azure Blob, Cloudflare R2, Supabase Storage, Backblaze B2), or to debug a sync that has fallen behind. Covers choosing a cadence versus real-time events, the one-click deploy templates, read-only credentials, deletion policy, prefixes and globs, reconciling on demand, and pausing. Use it whenever files live in a bucket and the user wants search to reflect changes, including deletes, without re-uploading by hand.
license: Proprietary
metadata:
  author: captain
  version: "0.2.0"
---

# Keeping a collection in sync

A sync binds one bucket (or prefix) to one collection. Captain indexes what's there, then keeps the collection current as files are added, changed, and deleted. Point it at the bucket the team already uses; don't build a copy step.

## Decide how fresh it needs to be

| Need | Setup |
| --- | --- |
| Changes show up within the hour; files change a few times a day | Cadence only: `sync_interval_minutes` of 15 to 60. |
| Changes must show up in near real time (a user uploads, then asks) | Cadence plus real-time events. Keep the cadence as the backstop; events are best-effort. |
| Bulk drops on a schedule (nightly export) | `sync_interval_minutes: null` (manual), then call reconcile after each drop. |

The minimum cadence is 5 minutes. Change detection compares each object's ETag, so an overwrite with the same size is still caught.

## Create it

`POST /v2/collections/{collection}/sync/{provider}` with `s3`, `gcs`, `azure`, `r2`, `supabase`, or `backblaze`. The target environment needs an API key first, or the request returns `412`.

Credentials should be read-only:

- **S3**: `assume_role` with `role_arn` and `external_id` (recommended), or an access key.
- **GCS**: a service account key with read access.
- **Azure Blob**: `container`, `account_name`, `account_key`.
- **R2, Supabase, B2**: S3-compatible access keys.

Never paste a key into chat or commit it. Have the user set it in their own console or a secret store.

Scope with `prefix`, `include_patterns`, and `exclude_patterns` (globs) so drafts, temp files, and exports you don't want searched stay out.

## Real-time events

Change events have to start in the customer's own cloud account, so the user deploys them there. The `runcaptain/captain-sync-templates` repo has a template per cloud:

- **AWS**: CloudFormation Launch Stack button or Terraform. Creates SNS wiring and a read-only role.
- **GCP**: Cloud Shell script or Terraform (Pub/Sub).
- **Azure**: Deploy to Azure button or one `az eventgrid event-subscription create`.
- **R2**: a Wrangler deploy or Terraform.
- **B2**: one setup script or Terraform.

Each template enrolls with Captain and reports success only when Captain returns the sync's subscribe URL. Have the sync id and API key ready before launching. For S3, enroll with `POST /v2/syncs/{id}/webhooks` and the SNS topic ARN; every other provider gets a private `ingest_url` to point notifications at. If that URL leaks, rotate it with `{"rotate_secret": true}` on the webhooks call and update the notification.

## Deletes

`deletion_policy` decides what happens when a file disappears from the bucket:

- `mirror` (default): remove it from the collection. Right for most products.
- `archive`: keep it but leave it out of search unless the query sets `include.archived`. Right when you must be able to show what an answer was based on after the source is gone.
- `ignore`: leave the indexed copy. Rarely what people want.

## Operating it

- Check health with `GET /v2/syncs/{id}` and the jobs it launches in `GET /v2/jobs`.
- Something looks stale: `POST /v2/syncs/{id}/reconcile` before investigating further.
- Pause with `PATCH /v2/syncs/{id}` `{"status": "paused"}`; resume with `"active"`.
- Changing `prefix`, patterns, `deletion_policy`, or cadence is a `PATCH`, not a new sync.
- Google Drive sync is set up in the dashboard only; it doesn't appear in `GET /v2/syncs`.
