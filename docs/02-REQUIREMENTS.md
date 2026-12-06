# 02 — Locked Requirements

This is the binding baseline. If code or platform limitations conflict with it, stop and explain the conflict; do not silently weaken requirements.

## Repository policy
- All source and documentation in one monorepo: squiraldot/QR-Files-System.
- Work directly on main.
- Never create branches, feature branches, release branches, or pull requests.
- Preserve existing approved behavior and inspect repository state before editing.
- ChatGPT GitHub integration is the intended repository workflow.
- GitHub-hosted Actions runners build the Debug APK; local machine/emulator is not a project prerequisite.

## Names
| Component | Name |
|---|---|
| System | QR Files System |
| Website | QR Sharing |
| Android app | QR Admin |
| Bot1 | QR Files Uploader |
| Bot2 | QR Files Provider |
| Worker slots | Download Worker 1–4 (logical concurrency slots, not Telegram bots) |

O-01 is LOCKED: one actual QR Files Provider Telegram bot identity serves download-side file access through four logical concurrent worker slots. Provider Worker 1–4 are not separate bot accounts or token identities.

## Platform responsibility
| Platform | Responsibility | Prohibited responsibility |
|---|---|---|
| GitHub | Monorepo, docs, Actions | Runtime secrets in source |
| Render | One service/container running Backend and Telegram Local Bot API; actual upload/download streaming | Treat ephemeral paths as permanent or assume persistent storage |
| Supabase | PostgreSQL metadata/state and private QR image storage | Public source-file archive |
| Vercel | QR Sharing frontend hosting | File-byte proxy/download gateway |
| Telegram | Private channel and file platform | Expose credentials or internal IDs to public |
| Flutter | Native Android admin client | Embed admin password, service-role key, bot tokens |

## Telegram
- Use official Telegram Local Bot API Server for the intended large-file workflow.
- Local Bot API documentation describes upload support up to 2000 MB and downloads without the hosted Bot API download-size limit. This is not a guarantee that the entire Render deployment can transfer 2 GB; validate end-to-end.
- Create one new private Telegram channel.
- Index only new files after activation; no historical scan/backfill.
- Bot1 uploads files into the channel.
- The single QR Files Provider bot is configured to receive `channel_post` updates from the private channel and stores its own bot-specific `file_id` for each file.
- Four bounded concurrent worker slots use that one Provider Bot identity and its file references to retrieve file bytes for Render streaming.
- A Provider Bot identity or channel-access outage affects all four slots; independent provider-bot failover is not included.
- Four slots are an initial concurrency target, not a guaranteed throughput or 2 GB simultaneous-download commitment; validate against the selected Render plan and Local Bot API.
- No normal bot DM functionality.
- A /start in DM may produce one restricted-access notice per Telegram user across all bots, then ignore further DM messages.
- Public delivery is through QR Sharing, not Telegram chat.

## QR Admin
- Flutter native Android app, not WebView.
- One QR Admin Login page using Supabase Auth; admin users are manually provisioned and public signup is disabled.
- Credentials are verified directly by Supabase Auth; Render validates Supabase-issued access JWTs and authorizes only provisioned admin identities.
- Dashboard, Upload Files, Files, QR Codes, Analytics, Status, Settings.
- Dashboard overview widgets can be added, removed, and reordered.
- Upload selected Android files to private Telegram channel through Bot1 and Render.
- Files catalog shows registered DB files and metadata.
- QR catalog supports preview, download, share.
- Analytics shows download activity.
- Status covers bots, Local Bot API, Supabase, Render, Vercel, GitHub Actions.
- Build Debug APK only. No release APK or Play Store publishing.

## QR Sharing and downloads
- QR opens public file detail page.
- Public metadata: filename, size, type, status; no internal Telegram identifiers.
- No login required.
- Every Get this File request creates a fresh token.
- Token is single-use and expires 30 seconds after creation.
- Confirmation dialog appears before download endpoint is called.
- Cancel does not consume token; token expiry continues.
- Actual file bytes always stream from Render.
- Reject HTTP Range/resume requests.
- Interrupted transfer requires a new Get this File request.
- Explain non-resumable behavior, but do not claim browser/OS pause controls can be disabled.

## Cache and file handling
- Supabase download path/reference cache TTL: 30 minutes.
- Download token TTL: 30 seconds.
- Cache stores access reference/path and metadata only, never full file bytes.
- Do not retain a permanent app-managed file cache/archive.
- Do not copy source files into Supabase Storage.
- Every Get this File request creates a new token even when a path reference is cached.
- Local Bot API's internal temporary filesystem use is unavoidable; do not misrepresent this as zero local storage.
- Detect stale paths after restart/redeploy and resolve them again.

## GitHub Actions
Independent workflows:
- backend-ci.yml: backend lint/type checks/unit tests.
- website-ci.yml: website lint/type checks/build.
- flutter-ci.yml: Dart format/analyze/unit/widget tests.
- debug-apk-build.yml: Debug APK artifact only.
- supabase-migration-check.yml: migration validation; no blind production mutation.
- render-deploy.yml: Render deployment.
- website-deploy.yml: Vercel deployment.

CI is separate from Debug APK artifact generation and deployment. Render deployment is automatic from main only after the corresponding GitHub Actions CI checks pass (Render deploy mode: **After CI Checks Pass**). Vercel website deployment is also automatic after its website CI checks pass. No separate manual production-deployment approval gate is required. Supabase migration validation remains separate and must not blindly mutate production. Owner manually smoke-tests Android app, website, Telegram workflow, and end-to-end journey.

## Completion
A phase is complete only when acceptance criteria are met, relevant automated tests pass, security behavior is reviewed, deployment evidence exists where applicable, and manual tests are documented. A successful build alone is not completion.


## Locked technology and deployment decisions
- Render topology: Backend and Telegram Local Bot API run in the same Render service/container.
- Both processes share the same service-local ephemeral filesystem; Backend can access Local Bot API paths within the container.
- No persistent disk. Files may disappear after restart/redeploy, so stale paths must be detected and re-resolved.
- Run both processes with reliable supervision, health checks, graceful shutdown, and explicit resource/concurrency limits.
- Backend framework: Python + FastAPI.
- QR Sharing framework: Next.js, hosted on Vercel.
- Download method: HTTP GET.
- Public QR URL: `https://qrsharing.com/f/{file_code}`.
- File code: cryptographically random opaque code, never sequential or derived from a database ID.
- Analytics, visitor, and download logs: maximum 7-day retention with mandatory automatic cleanup.

GET download tokens are sensitive bearer secrets. Redact token path segments from all logs, use HTTPS, set `Referrer-Policy: no-referrer`, and preserve the 30-second expiry and atomic one-time consumption.


## Additional approved requirements

- **Admin credentials (D-01):** Admin credentials are managed in Supabase Authentication. Admin login ID is email + password. Initial admin authentication is password-only (no MFA flow). No public signup, password-reset page, or in-app password-change flow.
- **Admin authorization (Q02/Q03):** Render authorizes admins by matching the verified Supabase JWT `sub` UUID against a server-side Render environment allowlist and verifies access JWTs with the project's asymmetric Supabase JWKS keys, including signature, algorithm, issuer, audience and expiry.
- **Admin session policy (Q04):** Use default Supabase Auth session policy; do not add custom session restrictions or an application session manager. Multiple-device/session behavior follows Supabase defaults.
- **Database access (Q06):** Backend-only application database access. QR Admin does not directly access application tables; Render uses its server-side credentials after JWT verification and admin authorization. RLS remains enabled.
- **Foreign keys (Q07):** Hybrid strategy: safe purely relational dependent rows may cascade; relationships involving Telegram/Storage or other external resources use restrictive FK behavior and explicit idempotent deletion orchestration.
- **Schema review (Q08):** Strict production schema review is mandatory before migrations are applied: exact columns/types, constraints, indexes, foreign keys/delete actions, uniqueness, and RLS policies must be inspected and approved.
- **Duplicate filenames (D-02):** Before transferring any file bytes, QR Admin sends only the selected filename to Render. Show **Verifying** while Render checks registered file names and active upload reservations in Supabase. If a matching filename exists, reject the upload with a clear duplicate-filename warning; do not transfer file bytes or create another Telegram post/file/QR record. If no match exists, atomically reserve the filename and only then show **Uploading** and begin the file transfer. Filename matching is the approved duplicate criterion; this is not content-hash detection.
- **QR deletion (D-03):** Provide a distinct admin action to delete a QR code. Delete its QR image object and corresponding QR database record. This action must not delete the Telegram original.
- **Telegram original deletion (D-03):** Provide a separate admin action to delete the original Telegram channel file. Permanently delete the linked QR image from the private Supabase `qr-codes` bucket and delete its `qr_codes` database record, along with all database records corresponding to the deleted Telegram source. Do not retain a soft-deleted, disabled/unavailable, tombstone, or orphaned QR record/image. This is the owner's explicitly confirmed deletion cascade.
- **Disabled QR (D-04):** When a disabled QR is opened, the public page displays “QR Code Disable”.
- **Maximum upload size (D-05):** The fixed maximum uploaded file payload is exactly 2,000,000,000 bytes (2000 MB using decimal units; not 2 GiB / 2,147,483,648 bytes). Enforce this same cap consistently at the app/API boundary and during streaming validation. HTTP multipart/request framing overhead is separate from the file-payload limit. This configured cap is not proof of end-to-end performance. Do not advertise reliable 2 GB support until the full Render + Local Bot API upload path passes representative tests.
- **GitHub Actions status (D-09):** Admin Status must show live workflow status and cached status records covering the most recent 7 days. Retention must not exceed the global 7-day ceiling.


## Additional owner-approved locked standards and policies

### API and Supabase Auth
- Prefix all application API routes with `/api/v1/`.
## Locked QR Admin authentication — Supabase Auth

Supabase Authentication is the sole authentication provider for QR Admin. Do not implement a separate custom authentication system in the Render backend.

- QR Admin exposes one authentication page: Login. The existing post-login admin areas (Dashboard, Upload Files, Files, QR Codes, Analytics, Status and Settings) remain part of the app. No signup, registration, password-reset or in-app password-change screens/endpoints.
- Create the authorized admin user(s) manually in the existing Supabase project's Authentication user management. Set their login ID/email and password there. Never commit credentials or place them in the APK/repository.
- Disable public signups. Only manually provisioned accounts may authenticate.
- QR Admin signs in directly with Supabase Auth using the configured login ID/email and password. Supabase verifies credentials and issues/refreshes/revokes its own session tokens.
- Use the official Supabase Flutter Auth client. Persist its session securely using Android Keystore-backed secure storage (a secure storage adapter); never persist the password or put session secrets in ordinary preferences.
- Logout calls Supabase Auth sign-out and clears local session material.
- Render does not verify passwords, generate its own admin access/refresh tokens, rotate custom refresh tokens, or maintain custom admin session families. It must validate Supabase-issued access JWTs (signature/accepted algorithm, issuer, audience, expiry) and authorize only explicitly provisioned admin identities, for example by matching the JWT subject to a server-side admin UUID allowlist in Render environment configuration. The allowlist is authorization configuration, not a second authentication system.
- Never trust user-editable `user_metadata` for admin authorization. The approved authorization source is exclusively the server-side Render environment allowlist of provisioned Supabase Auth user UUIDs; do not substitute JWT metadata claims.
- Supabase Auth owns refresh-token rotation, session lifecycle and its configured session policy. Do not implement custom admin-session tables, custom signed refresh-token logic, replay detection, or single-device enforcement in the application.
- Keep Supabase service-role/secret keys on Render only. QR Admin uses only the appropriate public/publishable Supabase key; a public key is not an authorization control.
- Keep backend admin endpoints protected by verified Supabase identity plus explicit admin authorization. RLS must still be enabled and correctly scoped; authenticated status alone does not grant access to every row.
- This replaces the former custom Render authentication design. No custom session policy is layered over Supabase Auth.

### File transfer, API formats and security
- Upload/download use bounded chunk streaming with backpressure; never buffer full files in RAM.
- JSON carries metadata/control/errors; file bytes use streamed binary/multipart bodies, never base64 for large files.
- Downloads use attachment disposition with a sanitized filename; prevent path/header injection.
- Authenticate Telegram webhooks and deduplicate by unique `update_id`; processing must be idempotent.
- Use Supabase Auth's configured authentication rate limits for login. Apply endpoint-specific Render rate limits to public metadata, token creation and downloads using multiple signals where appropriate. Return controlled 429/503 responses; expose `Retry-After` where applicable.
- Four Telegram worker slots are separate from HTTP stream concurrency. Apply configurable global active-stream, per-file and per-IP caps with bounded waiting. Numeric stream limits are benchmark-gated.

### Provider recovery and concurrency
- Retry transient Provider Bot/network failures up to three attempts per job, with configurable exponential backoff and jitter (initial schedule target 1s, 2s, 4s).
- Do not retry permanent failures blindly. After exhaustion, mark failed with sanitized reason and surface Provider Bot unavailable state. No independent bot failover.
- Four logical worker slots remain the initial target. HTTP active-stream/per-file/per-IP limits are separately configurable and finalized by Render load tests.

### Analytics
The only approved analytics events are `token_created`, `download_completed`, `download_failed`, `download_expired`, and `download_interrupted`. Do not add a `download_cancelled` event: canceling confirmation does not call the download endpoint.

### Approved 11-table application database inventory
The baseline is exactly: `files`, `qr_codes`, `provider_file_refs`, `download_link_cache`, `download_tokens`, `download_logs`, `upload_jobs`, `bot_updates`, `bot_dm_notices`, `admin_preferences`, and `system_health_logs`. Supabase Auth manages its own internal auth tables/sessions separately; do not create an application `admin_sessions` table.
- Use UUID internal IDs, BIGINT byte sizes and Telegram numeric identifiers, explicit foreign keys, unique constraints and appropriate lookup/expiry/time indexes.
- Keep provider-specific Telegram `file_id` in `provider_file_refs`; QR object paths in private Storage metadata; token SHA-256 digests only.
- Enable RLS; public clients must use narrow Render endpoints; service-role key remains Render-only.
- Exact SQL definitions and deletion actions are finalized in reviewed migrations before production; approval of the inventory is not proof that migrations exist.

### Duplicate filename check and deletion consistency
- D-02 duplicate prevention is filename-based, not content-based. QR Admin keeps the selected file local while it sends only the filename for preflight. Render checks registered filenames and active upload reservations before accepting file bytes. A match rejects the upload before any file-byte transfer to Render/Telegram. A non-match must be atomically reserved in the database before the app enters Uploading, preventing simultaneous same-name uploads from racing through the check. On successful upload, finalize the reservation as the registered file; on failed/cancelled upload, release or expire the reservation safely. Do not calculate or require SHA-256 content fingerprints for duplicate detection. Same content under a different filename is not detected; different content with an already-used matching filename is rejected.
- D-03 deletion uses idempotent retry-safe orchestration across Telegram, private QR Storage and PostgreSQL. Require admin authorization/confirmation, block public token creation while deletion is pending, recover partial failures, and remove all source-associated rows and QR image/row on successful completion. No completed deletion leaves tombstones/orphans.

### Token lifecycle and temporary filesystem
- Before consuming a token, validate file availability and reserve stream capacity. Capacity rejection does not consume the token.
- Atomically consume once immediately before streaming. Cancelled confirmation does not call download endpoint; expiry continues. Once consumed, interruption requires a new token; reject Range.
- Track active Local Bot API reads; never clean active-stream files. Cache expiry does not delete physical files. Re-resolve stale paths after restart/redeploy. Clean application-owned temporary staging safely; no permanent archive.

### Health, retention and job states
- Separate liveness and readiness checks. Monitor backend, Local Bot API, bots/channel ingestion, Supabase, Render, Vercel and GitHub Actions as applicable; show component status, timestamp and sanitized reason.
- Use UTC timestamps and automatically delete analytics, visitor and download logs at the seven-day boundary. Monitor cleanup and surface failures; minimize visitor data.
- Validated job states: `queued`, `processing`, `retrying`, `completed`, `failed`, and `cancelled` only where cancellation is supported. Download interruption is the `download_interrupted` event, not a new event name. Store sanitized error code/reason and attempt metadata.

## Additional locked requirements — Q11 to Q18

### Filename duplicate matching and reservation (Q11–Q12)
- Duplicate matching is case-insensitive and Unicode-normalized. Use a deterministic canonical comparison key based on Unicode NFC normalization and Unicode case-folding; retain the exact original filename separately for display and download.
- Do not collapse or ignore spaces, underscores, hyphens, punctuation, or other characters beyond the approved case/Unicode normalization behavior.
- A filename reservation is a renewable 15-minute lease. Upload heartbeats renew it while the upload is active. If heartbeats stop, the lease expires and becomes eligible for safe cleanup/reconciliation.
- Reservation acquisition must remain atomic across concurrent upload requests. Finalization, release, expiry and cleanup must be race-safe.

### Bot1 upload recovery (Q13)
- Before retrying a failed/uncertain Bot1 upload, reconcile the Telegram channel state to determine whether the post was already created; do not blindly create duplicate channel posts when the response was lost.
- Retry only transient failures, with a maximum of three total attempts per upload job. Permanent failures do not receive blind retries.
- Keep Bot1 upload retry state distinct from the already-approved Provider Bot download-side retry policy (D-06).

### File types (Q14)
- Accept all file types subject to the exact 2,000,000,000-byte file-payload cap.
- Sanitize filenames and validate MIME/type metadata. MIME metadata validation is not malware scanning and does not prove a file is safe.
- Serve downloads as attachments with safe headers; do not execute uploaded content on the QR Sharing origin.

### Admin provisioning and revocation (Q15)
- Manually create the admin account in Supabase Authentication, keep public signup disabled, and add that user's Supabase Auth UUID to the Render admin allowlist.
- To revoke access, remove the UUID from the Render allowlist immediately and disable the corresponding Supabase Auth user. Do not build a separate provisioning portal or custom admin-auth system.

### Visitor IP privacy (Q16)
- Store an HMAC-derived IP identifier for analytics/rate-limit correlation; do not persist raw IP addresses in analytics or download logs.
- Keep these records within the existing maximum seven-day retention. The HMAC key is a server-side secret and must never be exposed to clients or logs.
- Request-time IP signals may still be used transiently for rate limiting; do not treat the HMAC identifier as authentication.

### Debug APK distribution (Q17)
- Publish Debug APKs only as GitHub Actions workflow artifacts for manual owner download. Do not automatically publish them to GitHub Releases.

### Acceptance and verification (Q18)
- Required acceptance combines automated CI, owner manual smoke tests, a complete end-to-end workflow checklist, failure/recovery tests, and security checks.
- Representative large-file and concurrency load tests are not a mandatory Q18 acceptance gate because Option C was not selected. They may still be run as additional validation.
- The 2,000,000,000-byte configured cap is not proof of reliable 2 GB end-to-end operation. Do not advertise 2 GB reliability or claim numeric concurrency capacity without measured evidence.
