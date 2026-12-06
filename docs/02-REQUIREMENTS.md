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
- Admin login only; no signup.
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

CI is separate from Debug APK artifact generation and deployment. Owner manually smoke-tests Android app, website, Telegram workflow, and end-to-end journey.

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

- **Admin credentials (D-01):** Admin password changes are environment-variable-only. Update the Render-side configured login/password-hash variables; do not add an in-app password-change or self-service reset feature.
- **Duplicate uploads (D-02):** Detect duplicate uploads, warn the admin, and reject the duplicate. Do not create duplicate file or QR records.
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
- Never trust user-editable `user_metadata` for admin authorization. If trusted JWT metadata is used instead of a server-side UUID allowlist, it must be maintained only through trusted admin/server-side operations (for example `app_metadata`) and token refresh behavior must be accounted for.
- Supabase Auth owns refresh-token rotation, session lifecycle and its configured session policy. Do not recreate Q01/Q02/Q03 custom session tables, signed refresh-token logic, replay-detection logic, single-device enforcement, or a custom session table in the application schema.
- Keep Supabase service-role/secret keys on Render only. QR Admin uses only the appropriate public/publishable Supabase key; a public key is not an authorization control.
- Keep backend admin endpoints protected by verified Supabase identity plus explicit admin authorization. RLS must still be enabled and correctly scoped; authenticated status alone does not grant access to every row.
- This replaces the former custom Render authentication design and supersedes Q01, Q02 and Q03. The earlier Q04 Option C selection is obsolete and is not an active decision under this architecture.

### File transfer, API formats and security
- Upload/download use bounded chunk streaming with backpressure; never buffer full files in RAM.
- JSON carries metadata/control/errors; file bytes use streamed binary/multipart bodies, never base64 for large files.
- Downloads use attachment disposition with a sanitized filename; prevent path/header injection.
- Authenticate Telegram webhooks and deduplicate by unique `update_id`; processing must be idempotent.
- Endpoint-specific rate limits use multiple signals where appropriate. Login is strict, token creation is stricter than metadata, and downloads have concurrency protections. Return controlled 429/503 responses; expose `Retry-After` where applicable.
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

### Duplicate content and deletion consistency
- D-02 duplicate detection uses server-verified incremental SHA-256 content fingerprinting; filename/size alone are insufficient. Duplicate content is warned/rejected before a second retained Telegram source or duplicate file/QR registration. Use bounded ephemeral preflight/staging or an equally safe flow; no full-file RAM buffering or permanent source archive.
- D-03 deletion uses idempotent retry-safe orchestration across Telegram, private QR Storage and PostgreSQL. Require admin authorization/confirmation, block public token creation while deletion is pending, recover partial failures, and remove all source-associated rows and QR image/row on successful completion. No completed deletion leaves tombstones/orphans.

### Token lifecycle and temporary filesystem
- Before consuming a token, validate file availability and reserve stream capacity. Capacity rejection does not consume the token.
- Atomically consume once immediately before streaming. Cancelled confirmation does not call download endpoint; expiry continues. Once consumed, interruption requires a new token; reject Range.
- Track active Local Bot API reads; never clean active-stream files. Cache expiry does not delete physical files. Re-resolve stale paths after restart/redeploy. Clean application-owned temporary staging safely; no permanent archive.

### Health, retention and job states
- Separate liveness and readiness checks. Monitor backend, Local Bot API, bots/channel ingestion, Supabase, Render, Vercel and GitHub Actions as applicable; show component status, timestamp and sanitized reason.
- Use UTC timestamps and automatically delete analytics, visitor and download logs at the seven-day boundary. Monitor cleanup and surface failures; minimize visitor data.
- Validated job states: `queued`, `processing`, `retrying`, `completed`, `failed`, and `cancelled` only where cancellation is supported. Download interruption is the `download_interrupted` event, not a new event name. Store sanitized error code/reason and attempt metadata.

## Q02 — Admin refresh-token reuse detection (LOCKED)

- Use **Option A — Signed Refresh Token + Session ID** with the Q01 dedicated `admin_sessions` table. Keep the approved application database inventory at exactly 11 tables; do not add a separate token-history table.
- Every refresh token carries a digitally signed, cryptographically random high-entropy `sid` and unique `jti`, plus issue/expiry claims.
- Store only the SHA-256 digest of the current complete refresh token in `admin_sessions`; never store raw refresh tokens or previous-token history.
- Verify signature and allowed signing algorithm before trusting `sid` or other claims. For a correctly signed, unexpired token, compare its digest with the current stored digest for that session.
- A correctly signed, unexpired token for an existing session whose digest is no longer current is reuse/replay: revoke the affected session family and log a security event.
- The following six security requirements are mandatory:
  1. **Signature verification first:** Invalid signatures must not be trusted; a forged token must not be able to revoke a session through an untrusted `sid`.
  2. **Atomic rotation:** Only one concurrent refresh request may rotate a session successfully; use a transaction or conditional update.
  3. **Signing-key protection:** Keep signing secrets in Render environment configuration and define signing-key rotation/accepted-key validation.
  4. **High-entropy session ID:** Generate `sid` cryptographically randomly, never sequentially or predictably.
  5. **Replay response:** A validly signed, previously rotated token identifying the session triggers session-family revocation and security-event logging.
  6. **Expired tokens:** Reject expired tokens; expiry alone is not replay evidence and must not automatically revoke a session.
- Replay-triggered revocation may require the legitimate admin to log in again. This is an intentional security-versus-availability trade-off.
- Q02 approves the architecture and behavior; exact SQL columns, constraints, indexes, signing algorithm/key-rotation parameters, and implementation details still require schema/security review and tests.

## Q03 — Single active admin session (LOCKED)

- **Option B — Single Active Session:** each admin account has at most one active session across all devices.
- A successful login on a new device atomically revokes the previous active session and establishes the new session. The previous session's refresh token and access tokens must be rejected.
- Enforce the invariant server-side and in the database; client-side logout or best-effort sequencing is insufficient.
- Concurrent logins for the same admin must be serialized or protected by an equivalent database-enforced mechanism so they cannot leave multiple active sessions. The final successful transaction determines the sole active session.
- Session replacement must be atomic. If the transaction fails, do not report login success or leave a partially replaced/ambiguous state.
- Every authenticated request must reject access tokens associated with revoked sessions. Check session status or use an equivalent promptly consistent revocation mechanism; short access-token expiry alone is insufficient for immediate revocation.
- Refresh rejects revoked sessions and continues to enforce all Q02 signed-token, digest, expiry, replay-detection and atomic-rotation rules.
- Logout revokes the current session. Expired/revoked session cleanup is required.
- Log sanitized session replacement/revocation security events; never log raw access or refresh tokens.
- Trade-off: logging in on a second device signs out the first device. Multiple simultaneous admin devices are not supported.
- Exact SQL constraints/indexes, transaction/locking strategy and access-token revocation implementation remain subject to schema review and tests.
