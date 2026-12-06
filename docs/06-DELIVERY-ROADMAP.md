# 06 — Infrastructure, CI/CD, and Implementation Roadmap

## Target monorepo structure

QR-Files-System/
- apps/qr-admin/ — Flutter native Android app.
- apps/qr-sharing/ — public website frontend.
- services/backend/ — API, auth, uploads, downloads, Telegram/provider modules.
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

**Supabase:** existing project; PostgreSQL metadata/state; private qr-codes bucket for QR images only. Service-role key only on backend.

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

Workflows should run independently and use path filters where appropriate. Debug APK workflow must not produce release APK or publish to Play Store. CI tests, artifact build, and deployment remain separate.

## Environment variable categories
Document names and purpose with placeholders; never commit real values:
- Supabase URL and service-role key.
- Telegram bot tokens and private channel ID.
- Local Bot API URL/auth/config/working directory.
- Admin login ID and password hash.
- JWT/session signing key.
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

### Phase 03 — Flutter upload and file registration
Admin login; file picker; streamed Android-to-Render upload; backend-to-Telegram streaming; progress/job state; metadata registration; idempotent retry; validate large-file behavior.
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
- **Duplicate uploads (D-02):** Upload registration must warn and reject duplicates without creating duplicate Telegram/file/QR records.
- **Deletion (D-03):** QR-only deletion removes only its QR image and QR database row; it preserves the Telegram original and source file record. Telegram-original deletion removes the Telegram source, its associated QR image from private Supabase Storage, the QR database row, and all associated source database records. Implement coordinated, idempotent cleanup and safe retry handling for partial failures.
