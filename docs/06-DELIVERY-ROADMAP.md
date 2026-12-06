# 06 — Infrastructure, CI/CD, and Implementation Roadmap

## Target monorepo structure

QR-Files-System/
- apps/qr-admin/ — Flutter native Android app.
- apps/qr-sharing/ — public website frontend.
- services/backend/ — API, Supabase JWT verification/authorization, uploads, downloads, Telegram/provider modules.
- services/telegram-local-api/ — Local Bot API deployment assets/config.
- supabase/migrations/ — versioned SQL migrations.
- supabase/functions/ — only if justified; core file streaming remains on Render.
- infrastructure/render/
- infrastructure/vercel/
- infrastructure/docker/
- docs/
- .github/workflows/

This is the target structure, not a claim that these components already exist.

## Platform deployment
**GitHub:** single source monorepo, docs, Actions. main only; no branches/PRs.

**Render:** one service/container runs Backend (Python + FastAPI) and Telegram Local Bot API as separate processes. They share one ephemeral filesystem; no persistent disk. Runtime secrets in Render environment. Use reliable process supervision and health checks for both processes.

**Supabase:** existing project; Auth for QR Admin credentials and session lifecycle; PostgreSQL metadata/state; private qr-codes bucket for QR images only. Service-role key only on backend.

**Vercel:** QR Sharing frontend only. It calls Render for metadata/token operations. Download goes directly to Render. No file-body proxy.

**Telegram:** one new private channel, Bot1 uploader, and one QR Files Provider identity. Four logical download worker slots share that Provider Bot identity. Only new files indexed.

## Locked Render service and filesystem decision
Backend and Telegram Local Bot API run as separate processes in the same Render service/container and share its ephemeral filesystem. No persistent disk. Backend can directly access Local Bot API file paths within the container; no cross-service relay is required. Supervise both processes, expose health checks for both, handle graceful shutdown, and test resource contention, streaming, concurrency, timeouts, and restart recovery. Re-resolve stale paths after restart/redeploy.

## GitHub Actions — independent workflows
| Workflow | Work |
|---|---|
| backend-ci.yml | backend lint, type/static checks, unit tests |
| website-ci.yml | website lint, type checks, build |
| flutter-ci.yml | Dart format/analyze, unit/widget tests |
| debug-apk-build.yml | Debug APK artifact only |
| supabase-migration-check.yml | migration validation; no blind production mutation |
| render-deploy.yml | Render service deployment |
| website-deploy.yml | Vercel website deployment |

Workflows should run independently and use path filters where appropriate. Render deployment is automatic from main after required CI checks pass, using Render's **After CI Checks Pass** mode. Vercel deployment is automatic after website CI passes. No separate manual production deployment approval gate is required. Debug APK workflow must not produce release APK or publish to Play Store. Debug APK artifact generation and Supabase production migrations remain separate from automatic service deployment.

## Locked deployment trigger policy (Q10)
- A push to `main` triggers the relevant CI workflows.
- Render deploys automatically only after its required CI checks pass; configure Render's deploy mode to **After CI Checks Pass**.
- Vercel deploys automatically after website CI passes.
- No separate manual production deployment approval gate is part of the approved workflow.
- Debug APK artifact generation remains independent. Supabase migration CI validates migrations but does not automatically apply production schema changes.

## Environment variable categories
Document names and purpose with placeholders; never commit real values:
- Supabase URL and service-role key.
- Telegram bot tokens and private channel ID.
- Local Bot API URL/auth/config/working directory.
- Supabase project URL and public/publishable key for QR Admin.
- Render-side admin UUID allowlist and JWT verification configuration (no admin password or custom token-signing secret).
- Telegram webhook secret.
- Allowed QR Sharing origin.
- Rate-limit and concurrency settings.
- Monitoring credentials if used.

## Nine implementation phases

### Phase 01 — Repository and infrastructure foundation
Audit repo; establish monorepo structure; backend, Flutter, website skeletons; Supabase connectivity; Local Bot API deployment proof-of-concept; Render/Vercel foundations; independent workflows; health endpoints.
Acceptance: structure coherent, no secrets, CI runs independently, Debug APK artifact builds, deployment responsibilities documented.

### Phase 02 — Telegram ecosystem
Provision Bot1, the single QR Files Provider bot, and private channel; grant the Provider Bot the minimum channel-admin status needed to receive `channel_post` updates; validate that it receives new Bot1 uploads and captures its own bot-specific `file_id`; Local Bot API; new-post-only ingestion; update idempotency; restricted DM notice; bot health; configure the initial four-slot bounded worker pool.
Acceptance: Bot1 posts; Provider Bot receives the matching channel post and records its own valid `file_id`; new file registers once; duplicate updates are safe; no historical scan; global DM notice deduplication; four logical slots share one provider identity; worker concurrency is bounded and observable.

### Phase 03 — Supabase Auth, Flutter upload and file registration
Implement the single QR Admin Login page using Supabase Auth; manually provision admin user(s), disable public signup, secure session persistence with Android Keystore-backed storage, and validate Supabase JWT/admin allowlist on Render. Then implement file picker; streamed Android-to-Render upload; backend-to-Telegram streaming; progress/job state; metadata registration; idempotent retry; validate large-file behavior.
Acceptance: small/large tests within documented limit, bounded memory, no duplicate posts/records on retry.

### Phase 04 — QR generation and private catalog
Unique file code; QR generation; private Storage bucket; admin QR API; Flutter catalog, preview/download/share.
Acceptance: QR maps to correct file; bucket inaccessible anonymously; admin actions authorized.

### Phase 05 — Download gateway and token engine
Fresh 30-second tokens; hash-only storage; atomic single-use consumption; 30-minute path-reference cache; Local Bot API path resolution; single-Provider-Bot reference resolution and worker-pool recovery; bounded streaming; Range rejection; download logs and safe cleanup.
Acceptance: expiry/replay/race/cancel/range/interruption/path-stale tests pass; no full-file RAM buffering.

### Phase 06 — QR Sharing website
Public detail route; safe metadata; Get this File; Download action; confirmation warning; Render direct download; error states.
Acceptance: QR opens correct file; no login; fresh token; Vercel does not proxy bytes.

### Phase 07 — QR Admin management and analytics
Customizable dashboard; Files and QR catalogs; analytics; status; settings; secure session handling.
Acceptance: widgets persist; catalogs reconcile; analytics match logs; status distinguishes unavailable/not_configured; no secrets in app.

### Phase 08 — Security and performance hardening
RLS/auth review; token replay/race; single Provider Bot outage/recovery behavior; Local Bot API restart/stale paths; interruption; four-slot concurrency limits; rate limits; 2 GB target only if deployment plan permits; memory/disk pressure; log redaction.
Acceptance: security checklist passes; large-file limit evidenced; failure recovery works.

### Phase 09 — deployment and manual verification
Apply reviewed Supabase migrations; deploy Render and Vercel; build Debug APK; verify environment; run CI; owner manually tests app, website, Telegram, and end-to-end flow.
Acceptance: all critical journeys pass; status truthful; manual results recorded; production readiness not claimed prematurely.

## Manual verification is mandatory
Owner manually tests Android installation/login/upload, Telegram channel registration, QR catalog/share, public QR scan, token expiry/replay, confirmation cancel, actual Render download, interruption/no resume, and status page. CI passing does not replace these tests.


## Locked URL, framework, and retention decisions
- QR Sharing uses Next.js and is hosted on Vercel.
- Public URL: `https://qrsharing.com/f/{file_code}`; `file_code` is cryptographically random and opaque, never sequential.
- Download method is HTTP GET. Redact token path segments from logs and set `Referrer-Policy: no-referrer`.
- Analytics, visitor, and download logs must be automatically cleaned at 7 days; retention must never exceed 7 days.


## Approved operational acceptance criteria

- **2000 MB upload cap (D-05):** Enforce a fixed maximum uploaded file payload of exactly 2,000,000,000 bytes (2000 decimal MB; not 2 GiB / 2,147,483,648 bytes). Phase 03 and Phase 08 must test the full upload path and resource limits; the configured cap must not be represented as verified 2 GB capacity until those tests pass.
- **GitHub Actions status (D-09):** Phase 07 must present live workflow status plus cached status records for the previous 7 days, with source/timestamp clarity and automatic expiry within the global 7-day retention.
- **Duplicate filenames (D-02/Q09):** Before any file bytes are transferred, check only the selected filename against registered filenames and active reservations. Show Verifying during this preflight. Reject a matching name before file transfer; atomically reserve a non-matching name before switching the app to Uploading. Finalize/release reservations safely. No content-hash duplicate detection or upload staging.
- **Deletion (D-03):** QR-only deletion removes only its QR image and QR database row; it preserves the Telegram original and source file record. Telegram-original deletion removes the Telegram source, its associated QR image from private Supabase Storage, the QR database row, and all associated source database records. Implement coordinated, idempotent cleanup and safe retry handling for partial failures.


## Newly approved implementation and acceptance details

### Phase 02 — Telegram reliability
- Authenticate webhook requests and persist unique `update_id` before side effects; duplicate deliveries must be idempotent.
- Retry transient Provider Bot/network errors up to three attempts with configurable exponential backoff and jitter (initial target 1s, 2s, 4s). Permanent errors do not receive blind retries.
- After exhaustion, surface a sanitized failed/unavailable state. No independent Provider Bot failover.
- Verify provider file reference capture and retry/recovery with tests.

### Phase 03 — Upload and filename duplicate verification
- Keep the selected file on-device while the app sends only its filename for preflight.
- Show Verifying during the database check; reject a matching registered/active-reserved filename before transferring any file bytes.
- Atomically reserve a non-matching filename before showing Uploading. Finalize the reservation on successful registration; release/expire it safely on failure or cancellation.
- Do not hash file content or stage file bytes for duplicate detection. Test concurrent same-filename requests, reservation cleanup, retries and truthful UI state transitions.
- Use bounded streaming/backpressure, never whole-file RAM buffering.
- Enforce the exact 2,000,000,000-byte payload cap; do not claim tested 2 GB support until end-to-end evidence exists.

### Phase 05 — Token and streaming acceptance
- API routes use `/api/v1/`; metadata/control is JSON and file bodies are streamed binary/multipart.
- Download tokens are SHA-256-digest-only in the database, expire after 30 seconds and are atomically consumed once.
- Validate availability and reserve stream capacity before consuming token; capacity rejection does not burn token. Consume immediately before stream start.
- Stream bounded chunks with backpressure. Return attachment with sanitized filename. Reject Range/resume.
- Record only approved events: `token_created`, `download_completed`, `download_failed`, `download_expired`, `download_interrupted`.
- Provider recovery is bounded to three transient attempts with backoff/jitter. Permanent failures do not retry indefinitely.
- Test token race/replay, expiry, capacity rejection without consumption, interruption, filename sanitization, backpressure and stale path recovery.

### Phase 07 — Admin security, analytics and health
- Implement access + rotating refresh token sessions, Android Keystore-backed refresh storage, logout revocation and replay detection. Resolve durable session-state storage within the approved schema before implementation; do not silently add a table.
- Apply endpoint-specific rate limits and configurable concurrency controls.
- Analytics uses only the five approved event names and maximum seven-day retention.
- Status distinguishes liveness/readiness and reports component-level health with last-check timestamp and sanitized reason.
- Dashboard status displays live GitHub Actions state plus cached seven-day history.

### Phase 08 — Performance and recovery gates
- Four Provider worker slots remain the initial logical target; independently benchmark global active streams, per-file and per-IP limits. Set numeric caps from actual Render plan/resource tests.
- Test bounded queue/wait and controlled overload responses (429/503); do not assume four workers means four simultaneous large HTTP streams.
- Test temporary Local Bot API file lifecycle, active-stream-safe cleanup, ephemeral staging cleanup, restart/redeploy stale-path recovery and disk pressure.
- Test D-03 idempotent deletion across Telegram, QR Storage and PostgreSQL, including partial failures and safe retries. Verify no completed deletion leaves source records, QR objects or QR rows.
- Verify automated seven-day cleanup and failure visibility.

### Phase 09 — Database and production readiness
- Baseline inventory is exactly 11 tables. Version all schema changes as SQL migrations and validate via CI; no blind production mutation.
- Review all foreign keys, uniqueness, indexes and RLS policies before applying migrations.
- Resolve refresh-token session persistence without silently changing the approved table count; request owner approval if schema expansion is required.
- Owner manually verifies real Android, website, Telegram and end-to-end workflows. Documentation approval does not equal implementation, tests, deployment or 2 GB capability.

## Locked acceptance and Debug APK distribution — Q17–Q18

### Debug APK
The Debug APK workflow publishes a GitHub Actions artifact for manual owner download. It does not publish a GitHub Release automatically. Artifact generation remains separate from production deployment and production Supabase migrations.

### Required acceptance evidence
A phase or production-readiness claim requires:
- Relevant automated CI checks passing.
- Owner manual smoke tests for QR Admin, QR Sharing and the Telegram upload/download path.
- A completed end-to-end checklist covering upload preflight, reservation, Telegram registration, QR generation, public token issuance, confirmation, download and analytics.
- Failure/recovery tests, including uncertain Bot1 upload acknowledgement, reservation expiry/recovery, stale Telegram paths and interrupted downloads.
- Security checks covering Supabase JWT verification and admin allowlisting, webhook authentication/idempotency, token handling, safe file headers, rate limits, deletion recovery and log privacy.

Q18 Option B was selected. Representative large-file and concurrency load tests are not a mandatory acceptance gate under this decision, although they may be run as additional validation. The configured 2,000,000,000-byte maximum must not be presented as proven end-to-end 2 GB reliability, and concurrency ceilings remain benchmark-gated until measured.
