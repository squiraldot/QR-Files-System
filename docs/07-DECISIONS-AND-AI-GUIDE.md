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
10. Five bot names/roles are QR Files Uploader and Provider1–Provider4.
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

### Open decisions — never guess
**O-01 Provider topology:** four separate provider bot identities versus one provider identity with four concurrent worker processes. Telegram file_id is bot-specific. Four identities require each bot to obtain its own file_id for every file, potentially causing extra Telegram copies/posts. One identity with multiple workers avoids that identity-level duplication. Owner must choose.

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
7. Never assume one bot's file_id works for another bot.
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
