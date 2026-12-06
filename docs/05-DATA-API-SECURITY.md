# 05 — Database, Storage, API, Security

## Supabase database
Use the existing Supabase project. All schema changes must be version-controlled SQL migrations under supabase/migrations. Validate migrations before production application.

### Proposed tables
These are the design baseline; validate exact SQL types, constraints, and indexes against actual implementation before applying.

**files**
- id UUID primary key.
- file_code unique opaque public code.
- filename, size_bytes BIGINT, mime_type, status, created_at, updated_at.
- telegram_chat_id BIGINT and telegram_message_id BIGINT kept private.
- telegram_file_unique_id as identity hint only.
- Unique (telegram_chat_id, telegram_message_id).
- Bot-specific telegram_file_id belongs in provider_file_refs, not a universal field.

**qr_codes**
- id, file_id FK, public_url, storage_bucket default qr-codes, storage_path, status, created_at.
- Store object path, not a permanent public object URL.

**provider_file_refs**
- id, file_id FK, provider_key (the single configured Provider Bot identity key), telegram_file_id, telegram_message_id, status, created_at.
- Unique (file_id, provider_key). Under locked O-01, there is one active Provider Bot reference per file; worker slots do not create separate provider-reference rows.

**download_link_cache**
- id, file_id FK, provider_key (single Provider Bot identity), local_file_path, generated_at, expires_at, status.
- 30-minute TTL. Reference/path only; no file bytes.

**download_tokens**
- id, file_id FK, token_hash unique, created_at, expires_at, consumed_at, status.
- 30-second TTL. Store hash only, never raw token.

**download_logs**
- file_id, provider_key (single Provider Bot identity), worker_slot_id (1–4, operational telemetry), requested_at, completed_at, status (started/completed/failed), bytes_transferred, duration_ms.
- Avoid collecting unnecessary visitor data. Never store raw tokens.

**upload_jobs**
- idempotency key, admin identity, filename/size, job state, Telegram message identity when available, safe failure detail, timestamps.

**bot_updates**
- Telegram update_id unique, bot identity, receive/process timestamps, processing state, safe error summary.

**bot_dm_notices**
- Telegram user ID unique across all bots, notice timestamp, originating bot identifier.

**admin_preferences**
- dashboard widget order/visibility and supported UI preferences.

**system_health_logs**
- sanitized component status, check time, latency, safe error summary.

### Indexes and constraints
Unique file_code; unique Telegram chat/message pair; unique token_hash; token expiry/status index; path-cache file/expiry index; download-log file/time index; unique update_id; unique DM notice user ID; provider refs file/provider/status index.

## Storage
- Supabase Storage bucket qr-codes must be PRIVATE.
- It stores QR image objects only.
- No source file archive or permanent file-content cache.
- Admin QR access requires backend authorization and either short-lived signed URL or authenticated backend streaming.
- Never enable public read merely for convenience.

## RLS and database access
- Enable RLS on application tables.
- Public browser must not directly query privileged tables.
- Public metadata comes from narrow backend allowlisted endpoints.
- Supabase service-role key is Render-only.
- Backend must enforce admin authorization in addition to RLS.
- No privileged key in Flutter, website bundle, or Git repository.

## API baseline
Prefix: /api/v1. HTTPS in deployment. JSON for control/metadata; stream file bytes (never base64 large files). Validate all inputs. Use stable error codes and never return internal paths, Telegram IDs, SQL, or stack traces.

### Public
- GET /api/v1/files/{file_code}: safe filename, size, MIME type, availability only.
- POST /api/v1/files/{file_code}/get: creates fresh token each call; no login; rate-limited.
- GET /api/v1/download/{token}: Render gateway; atomically consume token, resolve the single Provider Bot identity's file reference and Local Bot API path within the same Render container, acquire one of four bounded worker slots, reject Range, stream bytes, and log the outcome. No cross-service relay. GET is locked; redact token path segments from logs and set `Referrer-Policy: no-referrer`.

### Admin (all require valid admin token)
- POST /api/v1/admin/auth/login
- POST /api/v1/admin/auth/logout
- POST /api/v1/admin/uploads
- GET /api/v1/admin/uploads/{job_id}
- GET /api/v1/admin/files
- GET /api/v1/admin/files/{id}
- GET /api/v1/admin/qr-codes
- GET /api/v1/admin/qr-codes/{id}/image
- GET /api/v1/admin/analytics
- GET /api/v1/admin/status
- GET/PATCH /api/v1/admin/settings

No signup endpoint. Telegram webhook endpoints must verify authenticity and deduplicate updates. Health endpoints distinguish liveness from readiness and must not leak sensitive diagnostics.

## Token correctness
On every Get this File:
1. Generate cryptographically secure random token.
2. Store only SHA-256 (or stronger suitable digest) of token.
3. created_at = current time; expires_at = created_at + 30 seconds.
4. Return raw token once over HTTPS.
5. On confirmed download, atomically consume exactly once.

Illustrative SQL:
UPDATE public.download_tokens
SET consumed_at = now(), status = 'consumed'
WHERE token_hash = :token_hash
  AND status = 'active'
  AND consumed_at IS NULL
  AND expires_at > now()
RETURNING file_id;

Concurrent replays must have only one winner. Canceling the confirmation dialog does not call this endpoint; token expiry continues.

## Non-resumable transfer
Reject Range requests consistently (for example 416 or documented 400). Do not advertise Accept-Ranges. Do not implement range slicing. If transfer is interrupted after token consumption, visitor must request a new token. Server cannot reliably disable browser/OS pause UI; it can only reject resume/range requests.

## Local path cache and storage reality
- Path-reference cache TTL 30 minutes.
- Fresh token on every request regardless of cache.
- Local Bot API getFile path may become invalid after Render restart/redeploy or ephemeral filesystem loss.
- Validate file exists/readable before stream; regenerate stale reference.
- DB cache expiry does not delete physical files.
- Cleanup is a separate filesystem lifecycle task and must not delete active stream files.
- Local Bot API internal filesystem use is unavoidable. No permanent app-managed duplicate archive is the goal, not a false claim of zero disk use.

## Admin authentication
- Login only, no signup.
- Server-side environment config: ADMIN_LOGIN_ID and ADMIN_PASSWORD_HASH.
- Use modern password hashing such as Argon2id.
- Never embed password/hash in APK or website.
- Signed expiring access token with signing key stored only on Render.
- QR Admin stores session using Android secure storage.
- Rate-limit login and use generic error responses.

## Secret and privacy rules
- Telegram bot tokens, Supabase service-role key, admin password hash, token signing key, webhook secret: server-side secrets only.
- GitHub Actions secrets only for deployment tasks that need them; never print them.
- Public API must not expose Telegram IDs, provider bot identity, local path, storage path, admin data, or raw errors.
- Redact tokens, credentials, signed URLs, and sensitive headers from logs.
- Validate filename, MIME, size, request framing; sanitize Content-Disposition filename.
- Stream with bounded memory/backpressure.
- Rate-limit metadata/token endpoints and cap concurrent large transfers at the configured worker-pool limit (initially four slots). Do not treat four slots as a guaranteed throughput or large-file concurrency promise.
- CORS is not authentication.
- Minimize visitor telemetry and define log retention before production.


## Locked analytics and visitor-log retention
- Analytics, visitor telemetry, and download event logs have a maximum retention of 7 days.
- Automated cleanup must delete eligible records once they reach 7 days of age; cleanup must be monitored and failures surfaced.
- Minimize visitor identifiers/IP collection. Never log raw tokens or secrets.

## Locked Provider architecture — O-01
- Use one actual Telegram Provider Bot identity for download-side file access and four logical concurrent worker slots behind it.
- The Provider Bot must receive new channel posts (`channel_post`) and capture its own bot-specific `file_id` for each file. Bot1's `file_id` is not interchangeable; `file_unique_id` is not downloadable.
- `provider_file_refs` stores the single Provider Bot identity's reference per file. Worker slots do not need separate provider references or duplicate Telegram posts.
- `download_logs.worker_slot_id` may record which logical slot handled a transfer; it is operational telemetry, not a Telegram bot identity.
- Bound the pool at four initially, make the limit configurable, and validate it under concurrent large-file tests. A failure of the single Provider Bot identity/channel access affects all slots; there is no independent bot failover.

## Same Render service/container and ephemeral filesystem
- Backend (Python + FastAPI) and Telegram Local Bot API run as separate processes inside the same Render service/container.
- Both share the service-local ephemeral filesystem. No persistent disk.
- Backend can open Local Bot API absolute file paths directly inside the same container; a cross-service streaming relay is not required.
- Use reliable process supervision, health checks for both processes, graceful shutdown, and resource/concurrency limits.
- After restart/redeploy, detect stale paths and re-resolve the Telegram file.
- QR Sharing uses Next.js on Vercel. Public route is `https://qrsharing.com/f/{file_code}` with cryptographically random opaque codes.
- Render download gateway uses GET. Redact token path segments from logs and set `Referrer-Policy: no-referrer`.


## Locked same-container deployment
Backend and Telegram Local Bot API run as separate processes in one Render service/container and share its ephemeral filesystem. Backend can directly access Local Bot API file paths within that container; no cross-service relay is required. No persistent disk. Supervise both processes, health-check each, and recover stale paths after restarts.


## Approved operational behavior

### Admin credential changes — D-01
Admin credentials are managed only through Render environment variables. Password changes require updating the configured password-hash variable (and redeploy/restart as required by the runtime). There is no in-app password change or self-service reset endpoint. Never store plaintext passwords or commit credential values.

### Duplicate upload rejection — D-02
Before registering a new upload, compare it against the system's defined duplicate identity/fingerprint. If it is a duplicate, return a clear warning and reject it; do not create a second file row, QR row, or Telegram copy. The exact fingerprint strategy must be implemented safely and consistently; do not silently equate filename-only matches with identical content.

### Deletion contracts — D-03
- QR-only deletion is a separate action: delete the QR image object from the private `qr-codes` bucket and delete its `qr_codes` database row. It must not delete the Telegram source message/file or the source `files` row.
- Telegram-original deletion is a separate action: delete the original Telegram channel message/file, permanently delete the associated QR image object from the private `qr-codes` Storage bucket, and remove the associated `qr_codes` row plus all database records corresponding to the deleted source. Do not retain a disabled/unavailable QR record. Treat the operation as an idempotent, coordinated cleanup: record/retry partial failures safely so Telegram deletion, Storage deletion, and database cleanup cannot silently drift apart.
- Both actions require authorization, explicit confirmation, idempotent cleanup, and safe handling of partial failures. Never leave untracked Storage objects or misleading active metadata.

### Disabled QR — D-04
The public QR Sharing page must show the exact state text “QR Code Disable” when the scanned QR is disabled. It must not offer token creation or download for that QR.

### Upload size — D-05
The fixed maximum uploaded file payload is exactly 2,000,000,000 bytes (2000 MB using decimal units; not 2 GiB / 2,147,483,648 bytes). Enforce the same byte limit at the app/API boundary and during streaming validation. HTTP multipart/request framing overhead is separate from the file-payload limit. This configured cap alone does not establish reliable end-to-end 2 GB support; prove it through tests on the actual Render plan and Local Bot API deployment.

### GitHub Actions status — D-09
Admin Status must combine live workflow status with cached status records for the most recent 7 days. Clearly distinguish live results from cached historical records and their timestamps. Cached records must be automatically pruned within the global maximum 7-day retention.
