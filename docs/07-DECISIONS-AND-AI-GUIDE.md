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
13. Admin login only; no signup.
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
| P-16 | APPROVED | Provide separate liveness and readiness health checks. |

Approval records the standards; it does not claim that the corresponding implementation or tests already exist. Other P-series proposals remain OPEN/PROPOSED unless separately approved.

## Approved product and operations decisions

| ID | Status | Approved decision |
|---|---|---|
| D-01 | APPROVED | Admin password changes are performed only by changing the relevant Render environment variables (including the password hash); no in-app password-change flow or self-service reset is provided. |
| D-02 | APPROVED | When an upload is identified as a duplicate, show a warning and reject the duplicate upload. Do not create another file/QR record. |
| D-03 | APPROVED — FULLY LOCKED | Owner explicitly confirmed: provide separate admin actions for QR-only deletion and Telegram-original deletion. QR-only deletion permanently removes only the QR image and QR database record; the Telegram original and source file record remain. Telegram-original deletion permanently removes the Telegram source, its linked QR image from the private Supabase `qr-codes` bucket, the linked `qr_codes` database record, and all database records belonging to that source. No soft-deleted, disabled, tombstone, or orphaned QR record/image is retained. |
| D-04 | APPROVED | When a visitor scans/opens a disabled QR code, QR Sharing displays the exact disabled-state message: “QR Code Disable”. |
| D-05 | APPROVED | Set a fixed maximum file payload size of exactly 2,000,000,000 bytes (2000 MB using decimal units). This is not 2 GiB / 2,147,483,648 bytes. Enforce the same cap consistently; end-to-end support must still be proven by deployment tests before being advertised as reliable. |
| D-09 | APPROVED | Admin dashboard GitHub Actions status must show live status and cached records for the most recent 7 days. Historical cache must not exceed the existing 7-day retention ceiling. |

D-03 is fully locked. Telegram-original deletion permanently deletes its associated QR image and QR database record as well as the source-related database records. No linked QR record/image is retained.

## Remaining decision status

P-03 through P-06, P-11 through P-15, P-17 and P-18 remain unapproved unless another explicit owner decision exists. D-06, D-07 and D-08 remain OPEN. D-03's linked-object cascade is fully approved and LOCKED. D-05's hard file-payload cap is exactly 2,000,000,000 bytes (2000 decimal MB), not 2 GiB. Do not infer approval from a proposal appearing elsewhere in the documentation.
