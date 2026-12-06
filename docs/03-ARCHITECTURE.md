# 03 — System Architecture

## Architecture pattern
Separate the control plane from the file data plane.

- Control plane: QR Admin, backend APIs, Supabase metadata, QR catalog, settings, analytics, health.
- File data plane: Android upload stream → Render backend → Telegram Local Bot API → private Telegram channel; download stream → Render backend → visitor browser.
- Public presentation: Vercel frontend calls Render for metadata/token operations. Vercel never carries file bytes.

## Components

### Flutter QR Admin
Native Android app. Handles the single Supabase Auth Login UI, file selection, upload progress, catalog browsing, QR preview/download/share, analytics, status, settings, and dashboard preferences. It is an API client, not a privileged database client. Use Supabase Auth client session handling and persist its session securely using Android Keystore-backed secure storage.

### Render backend
Locked framework: Python + FastAPI. Backend owns:
- Supabase-issued JWT validation and authorization of explicitly provisioned admin identities; Supabase Auth itself handles credential verification and session lifecycle.
- Public metadata and token APIs.
- Streaming upload ingress.
- Telegram Bot API and Local Bot API integration.
- Channel update processing/idempotency.
- File metadata and QR registration.
- Single Provider Bot file-reference resolution and four-slot concurrent download orchestration.
- Atomic token consumption.
- Non-resumable download streaming.
- Analytics and health/readiness endpoints.

### Telegram Local Bot API Server
Official TDLib Telegram Bot API server in local mode. Run it inside the same Render service/container as Backend. Both processes share the service-local ephemeral filesystem, so Backend can read a Local Bot API `getFile` path inside that container. The filesystem is not persistent and paths may disappear after restart/redeploy.

### Private Telegram channel
One new private channel is the source file platform. Only new uploads are indexed. Backend stores chat/message identity and bot-specific references privately.

### Supabase
PostgreSQL stores files, QR metadata, provider refs, tokens, download events, upload jobs, update idempotency, DM notice deduplication, preferences, and health snapshots. Private Storage bucket qr-codes stores QR images only.

### Vercel
Hosts QR Sharing frontend only. Calls Render for safe public metadata and token creation. Download link targets Render directly. No Vercel function should proxy the file body.

## Logical topology

QR Admin (Flutter) --Supabase Auth session/JWT over HTTPS--> Render Backend
QR Admin (Flutter) --Supabase Auth sign-in--> Supabase Auth
Render Backend --server credentials--> Supabase PostgreSQL and private Storage
Render service/container: Backend process <--> Local Bot API process (shared ephemeral filesystem; local authenticated/control interface)
Bot1 QR Files Uploader --> private Telegram channel <-- single QR Files Provider Bot (`channel_post` updates)
Render Backend: four bounded concurrent download worker slots share the single Provider Bot identity and its per-file references
Local Bot API <--> private Telegram channel
QR visitor --> Vercel QR Sharing frontend --metadata/token API--> Render
QR visitor browser --download URL--> Render streaming gateway

## Admin authentication flow
1. Admin credentials are manually provisioned in Supabase Authentication; public signup is disabled.
2. QR Admin shows one Login page and calls Supabase Auth directly.
3. Supabase verifies credentials and manages the issued session and refresh lifecycle.
4. QR Admin securely persists session material using Android Keystore-backed storage.
5. Admin API requests carry the Supabase-issued access JWT. Render verifies the JWT and checks the identity against its admin authorization allowlist.
6. Logout signs out through Supabase Auth and clears local session material.

No custom Render password verification, JWT issuance, refresh-token rotation, replay-detection, or `admin_sessions` table is part of this design.

## Upload flow
1. Admin selects a file in QR Admin; the file remains selected on the Android device.
2. App sends only the filename to the authenticated Render preflight endpoint. No file bytes are sent during filename verification.
3. QR Admin displays **Verifying** while Render checks the filename against registered files and active upload reservations in Supabase.
4. If a matching filename exists, Render rejects the request with a duplicate-filename result; the app keeps the selected file local and displays a clear duplicate warning. No file bytes are uploaded and no Telegram post is created.
5. If no match exists, Render atomically creates a filename reservation. This reservation must serialize concurrent checks so two uploads cannot both pass for the same filename.
6. Only after the reservation succeeds does QR Admin display **Uploading** and send the file bytes to Render. Render streams the bytes to Bot1 through the Local Bot API with bounded memory/backpressure; no full-file RAM buffering or application staging file is used for duplicate detection.
7. On successful Telegram posting, register the file/QR metadata and finalize the reservation. On failed/cancelled uploads, safely release or expire the reservation so it cannot block the filename indefinitely.
8. The Telegram channel update handler may see the same message; unique source identity prevents duplicate registration.
9. App receives upload job status and QR association.

Filename matching is the approved duplicate criterion, not content fingerprinting. Same content under a different filename is not detected; a different file with an already-registered matching filename is rejected.

## Download flow
1. Visitor opens the public QR file route: `https://qrsharing.com/f/{file_code}`.
2. Website requests safe metadata from Render.
3. Get this File requests a fresh token.
4. Backend stores only token hash, created time, expiry (+30 seconds), and file association.
5. Website presents Download action and warning.
6. Confirmation calls Render download endpoint.
7. Backend atomically consumes token.
8. Backend resolves the single Provider Bot identity's own file reference and Local Bot API path, then assigns the job to an available worker slot (maximum four concurrent slots).
9. Backend streams chunks with backpressure.
10. Range requests are rejected and outcome is logged.

## Trust boundaries
- Public visitor → Vercel: untrusted.
- Vercel → Render: public metadata/token APIs; rate-limit and validate.
- QR Admin → Render: authenticated admin.
- Render → Supabase: privileged server-only credentials.
- Render → Telegram: bot credentials server-only.
- Render → Local Bot API: restricted internal service.
- Download token: sensitive bearer-like one-time secret.

Never send bot tokens, Supabase service-role key, admin passwords, local filesystem paths, or raw Telegram file IDs to browser or APK. QR Admin uses only a public Supabase key; session credentials remain in secure storage.

## Availability constraints
- Local paths depend on Local Bot API filesystem state.
- Render ephemeral filesystem may lose files after restart/redeploy.
- Persistent disk has single-instance/scaling/deploy trade-offs; do not add one without proof that it is needed.
- Four logical worker slots share one Provider Bot identity; they are not four independent bot identities.
- The single Provider Bot identity is a shared dependency: its outage or loss of channel access affects all four worker slots.
- Four slots are a concurrency target, not a throughput guarantee; enforce a configurable cap and validate resource contention.
- Large files require streaming, bounded memory, backpressure, concurrency limits, timeout validation, and disk monitoring.
- Do not claim 2 GB support end-to-end until tested on selected Render plan.


## Locked deployment topology and framework choices
- Backend and Telegram Local Bot API run in the same Render service/container.
- Both processes share the same service-local ephemeral filesystem. No persistent disk.
- Backend uses Python + FastAPI.
- QR Sharing uses Next.js on Vercel; Vercel never proxies file bytes.
- Public QR URL: `https://qrsharing.com/f/{file_code}`. `file_code` is cryptographically random and opaque, never sequential.
- Download gateway uses HTTP GET. Token path segments must be redacted from logs; set `Referrer-Policy: no-referrer`.
- Analytics, visitor, and download logs have a maximum 7-day retention with automatic cleanup.

## Locked Provider architecture — O-01
Use one actual QR Files Provider bot identity with four logical concurrent download worker slots. The Provider Bot must receive each new source-channel post through `channel_post` updates and capture its own bot-specific `file_id`; Bot1's `file_id` is not interchangeable. Workers share the Provider Bot identity and references, so no per-worker Telegram copies are needed. The worker pool is bounded at four initially and must be configurable and load-tested. A Provider Bot identity or channel-access outage affects every worker; independent bot failover is not part of this design. Worker slots may be async tasks rather than separate OS processes.

## Same-container process and file-access contract
Local Bot API `getFile` returns a path on its service-local filesystem. Because Backend and Local Bot API run in the same Render container, Backend may access that path directly within the shared ephemeral filesystem; a cross-service streaming relay is not required. Keep the Local Bot API control interface restricted to the container. Run both processes under reliable supervision with separate health checks, graceful shutdown, bounded resource usage, and clear failure handling. Ephemeral paths may disappear on restart/redeploy and must be re-resolved.

## Locked upload preflight and recovery details — Q11 to Q13

The upload path performs filename-only duplicate preflight before transferring any file bytes. The comparison key uses deterministic Unicode NFC normalization plus Unicode case-folding, while the original filename is retained for display/download. Spaces, underscores, hyphens and punctuation are not stripped or treated as equivalent.

A successful preflight atomically creates a renewable 15-minute filename reservation. QR Admin sends upload heartbeats to renew the lease while transfer is active. If heartbeats stop, the lease expires and is cleaned up/reconciled safely. Concurrent uploads must not acquire the same canonical filename key.

For uncertain Bot1 upload outcomes, the backend must reconcile the Telegram channel before retrying, so a lost response after a successful post does not create a duplicate. Retry only transient failures and cap each upload job at three total attempts. This upload-side policy is separate from Provider Bot download-side retries.
