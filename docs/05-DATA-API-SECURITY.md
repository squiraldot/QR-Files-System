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

## Locked QR Admin authentication — Supabase Auth

Supabase Authentication is the sole authentication provider for QR Admin. Do not implement a separate custom authentication system in the Render backend.

- QR Admin exposes one authentication page: Login. The existing post-login admin areas (Dashboard, Upload Files, Files, QR Codes, Analytics, Status and Settings) remain part of the app. No signup, registration, password-reset or in-app password-change screens/endpoints.
- Create the authorized admin user(s) manually in the existing Supabase project's Authentication user management. Set their login ID/email and password there. Never commit credentials or place them in the APK/repository.
- Disable public signups. Only manually provisioned accounts may authenticate.
- QR Admin signs in directly with Supabase Auth using the configured login ID/email and password. Supabase verifies credentials and issues/refreshes/revokes its own session tokens.
- Use the official Supabase Flutter Auth client. Persist its session securely using Android Keystore-backed secure storage (a secure storage adapter); never persist the password or put session secrets in ordinary preferences.
- Logout calls Supabase Auth sign-out and clears local session material.
- Render does not verify passwords, generate its own admin access/refresh tokens, rotate custom refresh tokens, or maintain custom admin session families. It must validate Supabase-issued access JWTs (signature/accepted algorithm, issuer, audience, expiry) and authorize only explicitly provisioned admin identities, for example by matching the JWT subject to a server-side admin UUID allowlist in Render environment configuration. The allowlist is authorization configuration, not a second authentication system.
- Never trust user-editable `user_metadata` for admin authorization. If trusted JWT metadata is used instead of a server-side UUID allowlist, it must be maintained only through trusted admin/server-side operations (for example `app_metadata`) and token refresh behavior must be accounted for.
- Supabase Auth owns refresh-token rotation, session lifecycle and its configured session policy. Do not recreate Q01/Q02/Q03 custom session tables, signed refresh-token logic, replay-detection logic, single-device enforcement, or a custom session table in the application schema.
- Keep Supabase service-role/secret keys on Render only. QR Admin uses only the appropriate public/publishable Supabase key; a public key is not an authorization control.
- Keep backend admin endpoints protected by verified Supabase identity plus explicit admin authorization. RLS must still be enabled and correctly scoped; authenticated status alone does not grant access to every row.
- This replaces the former custom Render authentication design and supersedes Q01, Q02 and Q03. The earlier Q04 Option C selection is obsolete and is not an active decision under this architecture.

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

### Admin credentials and provisioning — Supabase Auth
Admin credentials are created and managed directly in the existing Supabase project's Authentication user management. Public signup is disabled. QR Admin has one Login page only; no signup, registration, password-reset or in-app password-change flow. Supabase Auth verifies credentials and owns session/refresh lifecycle. Render only validates Supabase-issued JWTs and checks the user identity against a server-side admin allowlist. Never commit credentials.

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


## Owner-approved security and transfer standards

### API and authentication
- All application API routes are versioned under `/api/v1/`.
## Locked QR Admin authentication — Supabase Auth

Supabase Authentication is the sole authentication provider for QR Admin. Do not implement a separate custom authentication system in the Render backend.

- QR Admin exposes one authentication page: Login. The existing post-login admin areas (Dashboard, Upload Files, Files, QR Codes, Analytics, Status and Settings) remain part of the app. No signup, registration, password-reset or in-app password-change screens/endpoints.
- Create the authorized admin user(s) manually in the existing Supabase project's Authentication user management. Set their login ID/email and password there. Never commit credentials or place them in the APK/repository.
- Disable public signups. Only manually provisioned accounts may authenticate.
- QR Admin signs in directly with Supabase Auth using the configured login ID/email and password. Supabase verifies credentials and issues/refreshes/revokes its own session tokens.
- Use the official Supabase Flutter Auth client. Persist its session securely using Android Keystore-backed secure storage (a secure storage adapter); never persist the password or put session secrets in ordinary preferences.
- Logout calls Supabase Auth sign-out and clears local session material.
- Render does not verify passwords, generate its own admin access/refresh tokens, rotate custom refresh tokens, or maintain custom admin session families. It must validate Supabase-issued access JWTs (signature/accepted algorithm, issuer, audience, expiry) and authorize only explicitly provisioned admin identities, for example by matching the JWT subject to a server-side admin UUID allowlist in Render environment configuration. The allowlist is authorization configuration, not a second authentication system.
- Never trust user-editable `user_metadata` for admin authorization. If trusted JWT metadata is used instead of a server-side UUID allowlist, it must be maintained only through trusted admin/server-side operations (for example `app_metadata`) and token refresh behavior must be accounted for.
- Supabase Auth owns refresh-token rotation, session lifecycle and its configured session policy. Do not recreate Q01/Q02/Q03 custom session tables, signed refresh-token logic, replay-detection logic, single-device enforcement, or a custom session table in the application schema.
- Keep Supabase service-role/secret keys on Render only. QR Admin uses only the appropriate public/publishable Supabase key; a public key is not an authorization control.
- Keep backend admin endpoints protected by verified Supabase identity plus explicit admin authorization. RLS must still be enabled and correctly scoped; authenticated status alone does not grant access to every row.
- This replaces the former custom Render authentication design and supersedes Q01, Q02 and Q03. The earlier Q04 Option C selection is obsolete and is not an active decision under this architecture.
- Download tokens are high-entropy random secrets. Store only SHA-256(token), never the raw value.

### Streaming and HTTP responses
- Uploads/downloads use bounded chunk streaming and backpressure. Never load a full file into RAM.
- JSON is used for control, metadata and structured errors. File content uses streamed binary/multipart bodies; large files are never base64-encoded.
- Download response uses attachment disposition and a sanitized filename. Remove path separators/control characters and prevent Content-Disposition/header injection.
- Reject Range requests and do not advertise resumable support. Interrupted transfer requires a fresh token.
- Keep Vercel out of all file-byte transfer; Render streams actual bytes.

### Webhooks, rate limits and concurrency
- Authenticate Telegram webhook requests with the configured secret.
- Persist unique Telegram `update_id` and make all update processing/side effects idempotent.
- Configure endpoint-specific rate limits: strict admin login throttling, public metadata limits, stricter token-creation limits and download protections. Use multiple signals where appropriate; IP-only throttling is insufficient. Return controlled 429 responses and `Retry-After` when appropriate.
- Four Provider worker slots are logical Telegram retrieval slots, not a global HTTP stream limit. Enforce separate configurable global active-stream, per-file and per-IP limits with bounded queue/wait behavior. Return controlled 429/503 responses when capacity is unavailable. Numeric stream ceilings are set only after Render load/resource tests.

### Duplicate fingerprinting and deletion consistency
- D-02 duplicate identity is server-verified SHA-256 of file content, calculated incrementally while streaming. Filename and size alone are insufficient.
- Coordinate hash preflight with Telegram forwarding so duplicate content does not leave a second retained channel source or create duplicate file/QR rows. Any ephemeral staging is bounded by the configured upload cap, is not a permanent archive, and must be cleaned safely.
- D-03 deletion is an idempotent orchestration across Telegram source deletion, private QR Storage object deletion and PostgreSQL cleanup. Require authorization and explicit confirmation. Recover partial failures; prevent public token creation while deletion is pending. On successful completion, remove all source-associated records and QR image/row; no tombstone or orphan remains.

### Token lifecycle and cache/filesystem cleanup
- Every Get this File creates a new 30-second token. Confirmation cancel does not consume it.
- Validate file availability and reserve required stream capacity before atomic token consumption. Capacity rejection must not burn a token. Consume exactly once immediately before streaming; after consumption, interruption requires a new token.
- Track active Local Bot API file reads. Cleanup must never remove a file used by an active stream.
- A 30-minute path-cache expiry does not delete the physical Local Bot API file. Re-resolve stale paths after restart/redeploy. Clean only application-owned temporary staging safely; no permanent source archive.
- Never log raw tokens, credentials, internal filesystem paths or sensitive headers.

### Analytics events and retention
Only these server analytics event names are approved: `token_created`, `download_completed`, `download_failed`, `download_expired`, and `download_interrupted`. Do not record `download_cancelled`; canceling the confirmation dialog never calls the download endpoint.
- Use UTC timestamps.
- Automatically delete analytics, visitor and download-log data at the seven-day boundary; monitor cleanup and surface failures.
- Minimize visitor identifiers and IP collection.

### Database inventory and access
The approved application baseline contains exactly 11 tables: `files`, `qr_codes`, `provider_file_refs`, `download_link_cache`, `download_tokens`, `download_logs`, `upload_jobs`, `bot_updates`, `bot_dm_notices`, `admin_preferences`, `system_health_logs`, and `admin_sessions`.
- Use UUID internal primary keys, BIGINT byte sizes/Telegram identifiers, explicit foreign keys, uniqueness constraints and indexes for file lookup, token expiry, cache expiry, updates and retention.
- RLS is enabled for application tables. Public clients access only narrow Render API endpoints. Supabase service-role key stays on Render.
- Exact SQL columns, FK deletion actions, constraints and RLS policies must be finalized in reviewed migrations before production application; the approved inventory does not imply migrations are already implemented.

## Q02 — Signed refresh-token reuse detection (APPROVED)

Use **Option A — Signed Refresh Token + Session ID**, in conjunction with the Q01 `admin_sessions` table. The application database remains at exactly 12 tables; do not add a token-history table.

- Each refresh token is digitally signed and contains a cryptographically random high-entropy `sid` and unique `jti`, plus issue and expiry claims.
- Store only SHA-256 of the complete current refresh token in `admin_sessions`; never store the raw refresh token or previous-token history.
- Verify the signature and allowed algorithm before trusting `sid` or any other claim. Then validate expiry and session state and compare the presented token digest to the current stored digest.
- A correctly signed, unexpired token whose `sid` identifies an existing session but whose digest no longer matches the current digest is evidence of refresh-token reuse. Revoke the affected session family and record a security event.
- Mandatory security requirements:
  1. **Signature verification first:** An invalidly signed/forged token must never be able to revoke a session using an untrusted `sid`.
  2. **Atomic rotation:** Use a transaction or conditional update so only one concurrent refresh request can replace the current digest successfully.
  3. **Signing-key protection:** Signing secrets remain in Render environment configuration. Define signing-key rotation and accepted-key validation.
  4. **High-entropy session ID:** Generate `sid` cryptographically randomly; never use sequential or guessable values.
  5. **Replay response:** A validly signed, previously rotated token identifying the session triggers session-family revocation and security-event logging.
  6. **Expired tokens:** Reject expired refresh tokens; expiry alone is not replay evidence and must not trigger automatic replay revocation.
- A replay-triggered revocation can force the legitimate admin to log in again; this is an intentional security-versus-availability trade-off.
- Architecture is approved; final SQL details, signing algorithm/key-rotation parameters, and implementation remain subject to schema/security review and testing.

## Q03 — Single active admin session (APPROVED)

Use **Option B — Single Active Session**: at most one active `admin_sessions` row per admin account across all devices.

- On a new successful login, atomically revoke the previous active session and create/activate the new session. The previous session's refresh token and access tokens must be rejected.
- Enforce this on the server/database, not through client-side logout or best-effort sequencing.
- Serialize concurrent login attempts for the same admin, or use an equivalent database-enforced strategy, so no two active sessions can remain. The final successful transaction determines the sole active session.
- Perform replacement atomically. If the transaction fails, do not report login success or leave a partially replaced/ambiguous session state.
- Every authenticated API request must reject access tokens associated with revoked sessions. Check current session status or implement an equivalent promptly consistent revocation mechanism; access-token expiry alone is not enough for immediate revocation.
- Refresh must reject revoked sessions while preserving Q02 signature verification, current-token digest comparison, expiry/replay rules and atomic rotation.
- Logout revokes the current session. Expired/revoked session cleanup is required.
- Record sanitized session replacement/revocation security events; never log raw access or refresh tokens.
- Trade-off: a new device login immediately signs out the previous device. Simultaneous multi-device admin sessions are not supported.
- Policy is approved; exact SQL constraints/indexes, transaction/locking strategy and access-token revocation implementation remain subject to schema review and tests.
