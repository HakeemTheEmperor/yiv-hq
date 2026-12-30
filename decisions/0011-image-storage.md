# 11. Image storage (v1) — a blob abstraction, local in dev, S3-compatible in prod

- **Status:** accepted
- **Date:** 2026-12-30
- **Repo:** yiv-server

## Context

The journal's "virtual journal" feel needs image uploads. The SPA and API are on separate hosts (`decisions/0008`), dev should need no cloud account, prod wants durable object storage — and we want to stay portable across object stores, not locked to one vendor.

## Decision

- A Go **`blob` package** with a `Store` interface (`Put`, `Open`/`URL`, `Delete`) and two implementations: **`local`** (dev — files under a configured root, served via `GET /api/attachments/{id}`) and **`s3`** (prod — any **S3-compatible** store via the AWS S3 SDK, served by redirecting to a short-lived **presigned URL**). Chosen at startup by `STORAGE_BACKEND` (`local` | `s3`).
- The one `s3` driver covers **AWS S3, Cloudflare R2, and any S3-API store** (MinIO, Backblaze B2, …) — the store is a **config choice, not a code change**: set `S3_ENDPOINT` to the provider's endpoint (R2's account endpoint, MinIO's host, …), or leave it empty for AWS S3, which uses `S3_REGION`.
- **Upload through the API** (multipart), not direct-to-store: the handler validates content type and a size cap, **strips EXIF** (phone GPS), decodes width/height, stores via the `blob.Store`, and writes the `attachments` row. One code path for dev and prod.
- `storage_key` is backend-agnostic (a relative path for local, an object key for s3).
- **Image limits (v1 defaults):** ≤ **10 MB** per image; **JPEG / PNG / WebP** only; ≤ **12** images per record; **no server-side thumbnails** — serve the full object and size with CSS (`width`/`height` drive layout without re-reading the file).
- Config: `STORAGE_BACKEND`, `BLOB_LOCAL_ROOT`, and the S3 set (`S3_ENDPOINT?`, `S3_REGION`, `S3_BUCKET`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_PUBLIC_BASE?`, `S3_FORCE_PATH_STYLE?`). Secrets in env, never in the repo.

## Consequences

- Dev needs no cloud account; prod is durable, offloaded, and **portable across S3-compatible providers** (R2 or AWS S3 are both just config), with the same upload/validation/EXIF path.
- Server-side EXIF stripping and validation are guaranteed (the reason we didn't pick direct-to-store presigned upload — that's a later optimization and would move EXIF/validation client-side).
- Thumbnails are deferred; `width/height` let the UI lay out without re-reading the file.
