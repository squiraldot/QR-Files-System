# 07 — Decision Register and AI Contributor Guide

## Decision status

### Locked
1. Project QR Files System; website QR Sharing; app QR Admin.
2. One monorepo: squiraldot/QR-Files-System.
3. Main branch only; no branches and no PRs.
4. Render handles backend and actual file transfer.
5. Vercel hosts public frontend only; never proxies file bytes.
6. Existing Supabase project: PostgreSQL plus private QR image storage.
7. Official Telegram Local Bot API Server is required for intended large-file design.
8. One new private Telegram channel; only new uploads indexed; no historical scan.
9. Bot1 QR Files Uploader.
10. Telegram bot identities: Bot1 QR Files Uploader and one QR Files Provider identity. Four concurrent download worker slots operate behind that single Provider Bot identity; Provider1–Provider4 are not four separate bot accounts.
11. No normal Telegram DM service; /start gets at most one shared restricted notice per user across bots.
12. Flutter native Android app, not WebView.
13. QR Admin has one Login page only; admin credentials are manually provisioned in Supabase Auth; no public signup.
14. App sections: Dashboard, Upload Files, Files, QR Codes, Analytics, Status, Settings.
15. Dashboard overview widgets add/remove/reorder.
16. Debug APK only; no release APK/Play Store.
17. Every Get this File creates a fresh token; token single-use, 30-second TTL.
18. Confirmation cancel does not consume token; expiry continues.
19. Non-resumable downloads; reject Range; interrupted transfer requires new token.
20. Supabase path-reference cache TTL 30 minutes, not file content.
21. No permanent application-managed source file archive or Supabase source-file cache.
22. Independent GitHub Actions for backend CI, website CI, Flutter CI, Debug APK, migration checks, Render deploy, Vercel deploy.
23. Owner manually tests app, website, bots, and full workflow.
24. Render topology: Backend and Telegram Local Bot API run in the same Render service/container.
25. The shared Render service/container uses an ephemeral filesystem; Backend and Local Bot API can access the same service-local filesystem. No persistent disk.
26. Backend framework: Python + FastAPI.
27. QR Sharing framework: Next.js.
28. Download method: HTTP GET.
29. Public URL: `https://qrsharing.com/f/{file_code}` using a cryptographically random opaque file code.
30. Analytics, visitor, and download logs have a maximum 7-day retention with automatic cleanup.

### Locked decisions
**O-01 — Provider architecture: one Provider Bot identity + four concurrent download worker slots.** The system uses one actual Telegram Provider Bot identity for download-side file access. Four logical worker slots process up to four concurrent download jobs, subject to configured capacity limits and measured Render/Local Bot API performance. Worker slots share the same Provider Bot credentials and bot-specific file references; they are not four Telegram bot identities and do not require four copies of each file.

The Provider Bot must be added to the private source channel with the required channel-admin status so it receives `channel_post` updates. It captures its own bot-specific `file_id` from each new channel post and stores that reference for download resolution. Bot1's `file_id` must never be substituted for the Provider Bot's `file_id`.

**O-01 accepted trade-off:** the four workers are not independent provider identities. If the single Provider Bot, its credentials, channel access, or its Local Bot API access becomes unavailable, all four worker slots are affected. Do not claim independent provider-bot failover. Worker-level retry and recovery remain required.

Worker slots are a logical concurrency limit, not a requirement to launch four operating-system processes. Prefer an appropriate bounded asynchronous worker/task pool for streaming I/O unless measured implementation needs justify separate processes. The limit must be configurable and tested; four is the initial configured target, not a proven four-download capacity for every Render plan.

## Technical facts that cannot be wished away
- Telegram file_id belongs to a specific bot identity; file_unique_id is not downloadable.
- Local Bot API getFile path is a local filesystem path, not a hosted one-hour HTTPS file URL.
- 30-minute DB cache expiry does not physically delete local files.
- Render ephemeral storage may disappear on restart/redeploy.
- Browser/OS pause controls cannot be disabled by server; server can reject resume/range requests.
- Telegram's 2000 MB Local Bot API upload capability does not prove the entire Render-based product supports 2 GB.

## Mandatory AI instructions
Any AI agent working on this repository must:
1. Read README and all relevant docs before coding.
2. Inspect actual repository state; do not assume target folders or features already exist.
3. Work on main only. Never create branches or PRs.
4. Preserve locked requirements.
5. Ask the owner about blocking OPEN decisions. Never silently decide.
6. Stream large files with bounded memory/backpressure; never buffer full file in RAM.
7. Never assume one bot's file_id works for another bot; store and use the single Provider Bot identity's own file_id for download access.
8. Create a new token on every Get this File; 30-second TTL; atomic one-time consumption.
9. Keep 30-minute path cache separate from file-content storage.
10. Reject Range/resume requests.
11. Keep Vercel out of file-byte transfer.
12. Keep secrets server-side and out of Git.
13. Keep QR Storage private.
14. Use migrations for schema changes and preserve RLS.
15. Add tests for idempotency, retries, token races/replay, expiry, Range rejection, stale path recovery, and authorization.
16. Keep CI, Debug APK build, and deployments separate.
17. Debug APK only.
18. Update docs and decision register when behavior/contracts change.
19. Verify actual test/build output before claiming success.
20. Distinguish implemented, tested, deployed, and manually verified.

## Task-start checklist
- Read docs/README.md and relevant specs.
- Inspect main branch and current diff/state.
- Identify affected locked requirements and open decisions.
- State scope for substantial changes.
- Implement smallest coherent change.
- Add/update tests and migrations.
- Update docs.
- Review final diff and secret exposure.
- Run relevant checks; report exact results and limitations.

## Completion report format
For each substantial task, report:
- Scope completed.
- Files changed.
- Architecture/requirement impact.
- Tests run and exact outcomes.
- Tests not executable and why.
- Deployment/manual verification still needed.
- Open decisions or blockers.

AI must act as a careful maintainer, not an autonomous product manager that can change the product.


## Locked implementation consequences

### Single Provider Bot + four concurrent worker slots
- Use one actual Telegram Provider Bot identity for download-side access.
- Add that bot to the private source channel with the required administrator status and subscribe to `channel_post` updates so it receives each new upload post.
- Capture and store the Provider Bot's own bot-specific `file_id` for each file. Bot1's file_id and `file_unique_id` are not downloadable substitutes.
- Run a bounded pool of four logical concurrent download worker slots. Slots share the same Provider Bot identity and file references; they do not create separate bot identities or duplicate channel posts per worker.
- Treat four as an initial concurrency setting, not a throughput guarantee. Enforce a configurable cap and validate it against Render CPU/RAM/disk/network, Local Bot API behavior, streaming backpressure, and real large-file tests.
- No independent provider-bot failover exists in this topology. A Provider Bot credential, channel-access, or API outage affects all worker slots. Implement health monitoring, bounded retries, and clear unavailable states.
- Worker slots need not be four OS processes; use bounded asynchronous tasks/slots unless testing demonstrates a need for process isolation.

### Same Render service/container + ephemeral filesystem
- Backend and Telegram Local Bot API run inside the same Render service/container, not as separate Render services.
- Both processes use the same service-local ephemeral filesystem, so Backend can access Local Bot API file paths within that container.
- No persistent disk. Files may disappear on service restart/redeploy; detect stale paths and re-resolve the Telegram file.
- Run both processes under a reliable process supervisor/entrypoint. Define health checks for both processes, graceful shutdown, restart behavior, and port binding so one process failure is visible and handled.
- Both processes share CPU, memory, disk, network, deploy, and restart lifecycle. Validate resource contention, concurrency, timeouts, streaming/backpressure, and large-file behavior. Do not claim end-to-end 2 GB support until tested.

### GET download token privacy
- GET is locked. Tokens are sensitive bearer secrets: redact token path segments from app/proxy logs, use HTTPS, set `Referrer-Policy: no-referrer`, and preserve atomic one-time consumption and the 30-second expiry.

### Seven-day retention
- Analytics, visitor telemetry, and download event logs must not be retained beyond 7 days.
- Automated cleanup must delete records once they reach 7 days; cleanup must be reliable and observable.
- Minimize visitor identifiers and IP collection; never log raw tokens or secrets.


## Approved technical standards

The following proposed standards have been explicitly approved by the owner:

| ID | Status | Approved standard |
|---|---|---|
| P-01 | APPROVED | Backend framework: Python + FastAPI. |
| P-02 | APPROVED | QR Sharing frontend: Next.js. |
| P-07 | APPROVED | Generate download tokens using a cryptographically secure random source. |
| P-08 | APPROVED | Use a cryptographically random, opaque public file code; never sequential or derived from a database ID. |
| P-09 | APPROVED | Generate QR images on the backend. |
| P-10 | APPROVED | Store QR image objects in the private Supabase Storage bucket `qr-codes`. |
| P-03 | APPROVED | Prefix application API routes with `/api/v1/`; future breaking contracts may use a new major API version. |
| P-04 | APPROVED | Supabase Auth is the sole QR Admin authentication and session provider; Render validates Supabase-issued JWTs and authorizes provisioned admin identities. |
| P-05 | APPROVED | QR Admin persists the Supabase Auth session securely using Android Keystore-backed storage; Supabase Auth SDK manages refresh/session lifecycle. |
| P-06 | APPROVED | Store only SHA-256 digest of high-entropy random download tokens; never persist raw token. |
| P-11 | APPROVED | Stream uploads/downloads in bounded chunks with backpressure; never buffer a complete source file in RAM. |
| P-12 | APPROVED | Send downloads as attachments using a sanitized filename in Content-Disposition; prevent path/header injection. |
| P-13 | APPROVED | JSON for control/metadata/errors; streamed binary or multipart bodies for file content; never base64-encode large files. |
| P-14 | APPROVED | All Supabase schema changes use version-controlled SQL migrations; CI validates migrations and does not blindly mutate production. |
| P-15 | APPROVED | Use authenticated Telegram webhooks and unique update_id idempotency; duplicate updates must not duplicate registration or side effects. |
| P-16 | APPROVED | Provide separate liveness and readiness health checks. |
| P-17 | APPROVED | Apply endpoint-specific rate limits with multiple signals and configurable policies; return controlled rate-limit responses. |
| P-18 | APPROVED | Use configurable global active-stream, per-file and per-IP concurrency limits alongside the four logical Provider worker slots; exact numeric stream limits are set after deployment benchmarking. |

Approval records the standards; it does not claim that the corresponding implementation or tests already exist. All P-series standards P-01 through P-18 are owner-approved; implementation and verification remain pending.

## Approved product and operations decisions

| ID | Status | Approved decision |
|---|---|---|
| D-01 | APPROVED | Supabase Auth is the sole credential verifier and session provider for QR Admin. Admin accounts are manually provisioned in Supabase Authentication; public signup is disabled. No custom Render password verifier or custom admin token/session system. |
| D-02 | APPROVED | When an upload is identified as a duplicate, show a warning and reject the duplicate upload. Do not create another file/QR record. |
| D-03 | APPROVED — FULLY LOCKED | Owner explicitly confirmed: provide separate admin actions for QR-only deletion and Telegram-original deletion. QR-only deletion permanently removes only the QR image and QR database record; the Telegram original and source file record remain. Telegram-original deletion permanently removes the Telegram source, its linked QR image from the private Supabase `qr-codes` bucket, the linked `qr_codes` database record, and all database records belonging to that source. No soft-deleted, disabled, tombstone, or orphaned QR record/image is retained. |
| D-04 | APPROVED | When a visitor scans/opens a disabled QR code, QR Sharing displays the exact disabled-state message: “QR Code Disable”. |
| D-05 | APPROVED | Set a fixed maximum file payload size of exactly 2,000,000,000 bytes (2000 MB using decimal units). This is not 2 GiB / 2,147,483,648 bytes. Enforce the same cap consistently; end-to-end support must still be proven by deployment tests before being advertised as reliable. |
| D-06 | APPROVED | Provider Bot recovery uses bounded retries: maximum three attempts per job for transient failures, exponential backoff with jitter (initial schedule target 1s, 2s, 4s; configurable), no blind retry for permanent errors, and a visible failed/unavailable state after exhaustion. No independent bot failover. |
| D-07 | APPROVED | Use configurable concurrency controls: four initial logical Provider worker slots plus separate global active-stream, per-file and per-IP limits, bounded waiting/queue behavior and controlled overload responses. Exact numeric active-stream limits are benchmark-gated, not guessed. |
| D-08 | APPROVED | Track exactly these analytics events: `token_created`, `download_completed`, `download_failed`, `download_expired`, `download_interrupted`. Do not add `download_cancelled`; canceling confirmation does not call the download endpoint and is not a server-authoritative event. |
| D-09 | APPROVED | Admin dashboard GitHub Actions status must show live status and cached records for the most recent 7 days. Historical cache must not exceed the existing 7-day retention ceiling. |

## Final owner-approved configuration — Q01 to Q10

| ID | Status | Locked decision |
|---|---|---|
| Q01 | LOCKED | QR Admin login identifier is email + password. Admin accounts are manually provisioned in Supabase Auth. |
| Q02 | LOCKED | Render authorizes admins by matching the verified Supabase JWT `sub` UUID against a server-side Render environment allowlist. Never trust user-editable `user_metadata`. |
| Q03 | LOCKED | Verify Supabase access JWTs using asymmetric signing keys and Supabase JWKS; validate signature, accepted algorithm, issuer, audience and expiry. |
| Q04 | LOCKED | Use the default Supabase Auth session policy. No custom session restrictions or application session manager; multiple-device behavior follows Supabase defaults. |
| Q05 | LOCKED | Password-only admin authentication for the initial system. No MFA/TOTP flow is included. This accepts the increased account-compromise risk; use strong unique credentials and Supabase login rate limits. |
| Q06 | LOCKED | Backend-only application database access. QR Admin does not directly access application tables; Render verifies identity/authorization and performs DB operations. RLS remains enabled. |
| Q07 | LOCKED | Hybrid foreign-key strategy: cascade safe purely relational dependents; restrict critical Telegram/Storage relationships and handle them through explicit idempotent deletion orchestration. |
| Q08 | LOCKED | Strict production schema review before migration: exact columns/types, constraints, indexes, FK/delete actions, uniqueness and RLS policies must be reviewed. |
| Q09 | LOCKED | Filename-only duplicate prevention: app sends only the selected filename for preflight while the file remains local. UI shows Verifying during DB check; matching registered/active-reserved filename is rejected before any file bytes are sent. A no-match result must atomically reserve the filename; only then show Uploading and start file transfer directly to Telegram through Render. Finalize reservation on success; release/expire on failure/cancellation. No content hashing or file staging for duplicate detection. This does not detect identical content under different names and rejects different content with an already-used name. |
| Q10 | LOCKED | Automatic deployment from main after required CI checks pass. Render deploy mode must be **After CI Checks Pass**. Vercel deploy follows successful website CI. No separate manual production approval gate; Debug APK and production Supabase migrations remain separate workflows. |

Q01–Q10 are owner-approved decisions. They record the target configuration, not proof that the relevant controls, workflows, schema, or deployments have already been implemented or tested.

D-03 is fully locked. Telegram-original deletion permanently deletes its associated QR image and QR database record as well as the source-related database records. No linked QR record/image is retained.

## Remaining decision status

All P-series standards P-01 through P-18 listed as APPROVED above are owner-approved. D-01 through D-09 are APPROVED. Supabase Auth is the sole QR Admin authentication provider; no custom admin-session architecture is used. The application database inventory is 11 tables; Supabase manages its internal Auth tables separately. P-18/D-07 numeric concurrency ceilings remain intentionally benchmark-gated; the policy and control model are locked, not unmeasured capacity numbers. D-03's linked-object cascade is fully approved and LOCKED. D-05's hard file-payload cap is exactly 2,000,000,000 bytes (2000 decimal MB), not 2 GiB.

## Newly locked implementation contracts

### P-03 to P-06 — API and Supabase Auth integration
- All application API routes use the `/api/v1/` prefix. Breaking API contracts require a deliberate new version.
- Supabase Auth verifies admin credentials and manages access/refresh tokens and session lifecycle. QR Admin has one Login page; admin users are manually provisioned and public signup is disabled.
- Persist the Supabase Auth client session securely using Android Keystore-backed storage; never store passwords or embed secrets in the APK.
- Render validates Supabase-issued access JWTs and authorizes only identities on a server-side admin UUID allowlist. Do not trust user-editable `user_metadata` for authorization.
- Do not implement a custom password verifier, access/refresh token issuer, refresh replay detector, single-device session manager, or application `admin_sessions` table.
- Download tokens are separate from admin authentication: generate high-entropy random secrets, store only SHA-256(token), and consume atomically.

### P-11 to P-15, P-17 and P-18 — transfer/API/security
- File upload and download use bounded chunk streaming with backpressure. Never buffer the whole file in RAM or base64 JSON.
- Download responses use attachment disposition and a sanitized filename. Strip path separators/control characters and prevent header injection while preserving a safe readable filename.
- JSON carries control, metadata and structured errors; file bytes travel as streamed binary/multipart bodies.
- Supabase schema changes are versioned SQL migrations. CI validates migration ordering/syntax and safe schema behavior; production migrations are reviewed/applied deliberately, not blindly by CI.
- Telegram webhook requests must be authenticated with the configured secret. Persist unique `update_id` before side effects; processing must be idempotent and safely retryable.
- Use Supabase Auth's configured rate limits for login. Render applies endpoint-specific limits to public metadata, stricter token creation, and download/concurrency protection using multiple signals where appropriate. Return controlled 429 responses and Retry-After where applicable. Do not treat IP alone as identity or authentication.
- Concurrency policy separates four logical Telegram Provider worker slots from HTTP active streams. Enforce configurable global active-stream, per-file and per-IP limits, bounded queue/wait behavior and controlled 429/503 overload responses. Exact numeric stream ceilings must be established by measured Render/Local Bot API capacity tests; four Provider worker slots are not a four-stream or throughput guarantee.

### D-06 and D-07 — recovery and concurrency
- Retry only transient Provider/Telegram/network failures. Maximum three attempts per job; suggested initial exponential delays are 1s, 2s and 4s with jitter, configurable. Permanent conditions (for example deleted source message, invalid reference or revoked access) fail without blind retries.
- After retry exhaustion, mark the job failed, expose a sanitized reason and component health state, and return a controlled unavailable/failure response. One Provider Bot outage affects all four worker slots; no independent bot failover.
- Stale Local Bot API paths after restart/redeploy are re-resolved. Retry logic must be bounded and idempotent.
- The four logical worker slots remain the initial target. Global/per-file/per-IP stream limits and bounded waiting are separate controls. Numeric limits are finalized only after resource and load testing on the selected Render plan.

### D-08 — authoritative analytics events
Only these five event names are approved: `token_created`, `download_completed`, `download_failed`, `download_expired`, `download_interrupted`.
- `token_created`: fresh token successfully issued.
- `download_completed`: full response stream completed successfully.
- `download_failed`: a request/transfer failed for a recorded operational reason.
- `download_expired`: an expired token was presented.
- `download_interrupted`: transfer began but did not complete.
Do not record `download_cancelled`. Canceling the confirmation dialog does not call the download endpoint; client-side cancellation telemetry is outside this approved server analytics contract. Keep the global seven-day maximum retention.

### Locked 11-table database baseline
The application database baseline is exactly these 11 tables: `files`, `qr_codes`, `provider_file_refs`, `download_link_cache`, `download_tokens`, `download_logs`, `upload_jobs`, `bot_updates`, `bot_dm_notices`, `admin_preferences`, `system_health_logs`.
- Use UUID primary keys for internal entities, opaque unique `file_code`, BIGINT for byte sizes and Telegram numeric identifiers, explicit foreign keys, unique constraints, status/timestamp fields, and indexes for lookup/expiry/retention paths.
- Keep bot-specific `file_id` only in `provider_file_refs`; one active Provider Bot reference per file under O-01.
- Store QR object paths (not public URLs) in `qr_codes`; bucket remains private and QR images only.
- Store only token hashes in `download_tokens`; enforce unique hash and expiry/status indexes.
- Keep visitor data minimal. All analytics/download/visitor records expire within seven days.
- Enable RLS on all application tables; public browser access goes through narrow Render APIs. Supabase service-role key is Render-only.
- Exact SQL definitions, deletion/FK actions and RLS policies must be reviewed in migrations before production; the approved table inventory and design principles are locked, not a claim migrations already exist.

### D-02 / Q09 — filename-only duplicate prevention (LOCKED)
QR Admin keeps the selected file on the Android device and sends only its filename to Render for preflight. The UI shows **Verifying** while Render checks registered filenames and active upload reservations in Supabase. A matching filename is rejected before any file bytes are sent; show a clear duplicate-filename warning. For a no-match result, Render must atomically reserve the filename to prevent concurrent same-name uploads from racing through the check. Only after reservation succeeds does the app show **Uploading** and begin sending file bytes directly through Render to Telegram. Finalize the reservation after successful registration; release it on terminal failure/cancellation and safely expire abandoned reservations. Do not stage the selected file on Render or calculate content hashes for duplicate prevention. This is filename-based, not content-based: same content with a different name is not detected, and different content with an existing name is rejected. Exact filename canonicalization and database constraints are finalized in the strict schema review.

### D-03 — coordinated deletion consistency
Implement deletion as an idempotent, retry-safe orchestration across Telegram, private Supabase QR Storage and PostgreSQL. Require authorization and explicit confirmation. Do not remove the final source database records until external deletion steps have succeeded or are safely reconciled; on partial failure, keep the operation recoverable and prevent the public QR from issuing tokens. On successful completion, permanently remove the Telegram original, linked QR object, QR row and every source-related database record. No completed deletion may leave a tombstone, disabled QR record, orphaned image or source metadata. Retry/reconciliation must not repeat harmful side effects.

### Token lifecycle
- Create a fresh random token on every Get this File request; store only its SHA-256 digest and set expiry to creation time + 30 seconds.
- Confirmation cancel does not call the download endpoint; token remains unused until expiry.
- Before consuming the token, validate request, file availability and acquire/reserve required stream capacity. If capacity is unavailable, return controlled overload without consuming the token.
- Atomically consume the token exactly once immediately before beginning the actual stream. Concurrent replays have one winner. Once consumed/streaming begins, interruption requires a new token; never permit resume/range reuse.
- Do not log raw tokens; redact token URL path segments, use HTTPS and `Referrer-Policy: no-referrer`.

### Temporary Local Bot API file lifecycle
- Local Bot API may use its own temporary filesystem; this is unavoidable. Do not create a permanent app-managed source archive or Supabase source-file cache.
- Track active reads/streams and never clean a file that an active stream is using.
- Expired cache entries are references only; cache expiry does not delete physical files.
- Re-resolve missing/unreadable paths after Render restart/redeploy. Use bounded cleanup for application-owned temporary staging files and report disk pressure; never assume ephemeral files persist.
- Process restarts, graceful shutdown and cleanup must not silently corrupt active transfer state.

### Health checks and operational status
- P-16 liveness reports whether a process is alive; readiness reports whether it can safely serve its role.
- Monitor backend and Local Bot API separately, plus Bot1, Provider Bot/channel ingestion, Supabase, Render, Vercel and GitHub Actions as applicable.
- Show component-level status, last checked time and sanitized reason. Dependency failure must not be disguised as overall healthy. Never expose secrets, internal paths or raw stack traces.
- Health checks must be cheap and bounded; distinguish missing configuration from temporary outage.

### Seven-day retention
- Use UTC timestamps for event/log retention.
- Automatically delete analytics, visitor and download-log records at or before the seven-day retention boundary; monitor cleanup execution and surface failures.
- Minimize visitor identifiers and IP collection. Never retain raw tokens, credentials or unnecessary personal data in logs.

### Upload/download job states
Use explicit, validated job states: `queued`, `processing`, `retrying`, `completed`, `failed`, and `cancelled` only where cancellation is genuinely supported (for example an upload job cancelled before irreversible Telegram posting). Keep download interruption as the approved `download_interrupted` analytics event, not an extra analytics event name. Store timestamps, attempt count and sanitized error code/reason; never expose internal stack traces or credentials.

## Superseding authentication decision — Supabase Auth (LOCKED)

The owner replaced the custom QR Admin authentication design with Supabase Auth as the sole authentication provider. Admin user(s) are manually created in the existing Supabase project's Authentication user management; public signup is disabled. QR Admin has one Login page only, with no signup/registration, password-reset, or in-app password-change flow. The Supabase Flutter Auth client verifies credentials and manages session/refresh lifecycle. Session material is persisted securely using Android Keystore-backed storage. Render verifies Supabase-issued JWTs and authorizes only identities on a server-side admin UUID allowlist. No custom password verifier, Argon2id login, custom access/refresh token issuer, custom refresh rotation/replay detection, single-device enforcement, or application `admin_sessions` table is permitted under this decision. The application DB baseline returns to 11 tables; Supabase's internal Auth schema is separate. This is the sole active QR Admin authentication decision.

## Final owner-approved configuration — Q11 to Q18

| ID | Status | Locked decision |
|---|---|---|
| Q11 | LOCKED | Filename duplicate matching is case-insensitive and Unicode-normalized. Use Unicode NFC normalization plus case-folding for a deterministic comparison key; preserve the original filename. Do not ignore spaces, underscores, hyphens or punctuation. |
| Q12 | LOCKED | Filename reservations use a renewable 15-minute lease, refreshed by upload heartbeats. Expired leases are reconciled/cleaned safely. |
| Q13 | LOCKED | Before retrying a failed/uncertain Bot1 upload, reconcile Telegram channel state to avoid duplicate posts. Retry transient failures only, maximum three total attempts per upload job. This is separate from Provider Bot D-06 retries. |
| Q14 | LOCKED | Accept all file types within the 2,000,000,000-byte payload cap. Sanitize filenames and validate MIME/type metadata; this is not malware scanning. Deliver as safe attachments and prevent execution on the QR Sharing origin. |
| Q15 | LOCKED | Manually provision admins in Supabase Auth, keep public signup disabled, and add the Auth UUID to the Render allowlist. Revoke by removing allowlist access immediately and disabling the Supabase Auth user. |
| Q16 | LOCKED | Store HMAC-derived IP identifiers rather than raw IP addresses in analytics/download logs; keep the HMAC key server-side and retain records for no more than seven days. |
| Q17 | LOCKED | Debug APKs are distributed only as GitHub Actions artifacts for manual owner download; no automatic GitHub Release publication. |
| Q18 | LOCKED | Acceptance requires automated CI, owner smoke tests, a complete end-to-end checklist, failure/recovery tests and security checks. Mandatory representative large-file/concurrency load testing was not selected; 2 GB reliability and numeric capacity remain unproven until measured. |

Q11–Q18 are owner-approved and locked. They record product and engineering requirements, not proof of implementation, testing, deployment, or production readiness.
