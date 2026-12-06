# 03 — System Architecture

## Architecture pattern
Separate the control plane from the file data plane.

- Control plane: QR Admin, backend APIs, Supabase metadata, QR catalog, settings, analytics, health.
- File data plane: Android upload stream → Render backend → Telegram Local Bot API → private Telegram channel; download stream → Render backend → visitor browser.
- Public presentation: Vercel frontend calls Render for metadata/token operations. Vercel never carries file bytes.

## Components

### Flutter QR Admin
Native Android app. Handles login UI, file selection, upload progress, catalog browsing, QR preview/download/share, analytics, status, settings, and dashboard preferences. It is an API client, not a privileged database client. Store session material using Android secure storage.

### Render backend
Locked framework: Python + FastAPI. Backend owns:
- Admin authentication/authorization.
- Public metadata and token APIs.
- Streaming upload ingress.
- Telegram Bot API and Local Bot API integration.
- Channel update processing/idempotency.
- File metadata and QR registration.
- Provider selection and stream orchestration.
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

QR Admin (Flutter) --HTTPS/admin token--> Render Backend
Render Backend --server credentials--> Supabase PostgreSQL and private Storage
Render service/container: Backend process <--> Local Bot API process (shared ephemeral filesystem; local authenticated/control interface)
Local Bot API <--> private Telegram channel
QR visitor --> Vercel QR Sharing frontend --metadata/token API--> Render
QR visitor browser --download URL--> Render streaming gateway

## Upload flow
1. Admin selects file in app.
2. App streams file to Render using authenticated request.
3. Backend validates admin, size, MIME metadata, filename, and upload state.
4. Backend streams to Bot1 via Local Bot API; no full-file RAM buffering.
5. Telegram confirms channel post/message.
6. Backend registers metadata idempotently.
7. Channel update handler may see same message; unique source identity prevents duplicate row.
8. QR metadata/image is generated and stored privately.
9. App receives upload job status and QR association.

## Download flow
1. Visitor opens QR file route (final route pattern is OPEN).
2. Website requests safe metadata from Render.
3. Get this File requests a fresh token.
4. Backend stores only token hash, created time, expiry (+30 seconds), and file association.
5. Website presents Download action and warning.
6. Confirmation calls Render download endpoint.
7. Backend atomically consumes token.
8. Backend resolves a valid provider-specific file reference and Local Bot API path.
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

Never send bot tokens, Supabase service-role key, admin password/hash, local filesystem paths, or raw Telegram file IDs to browser or APK.

## Availability constraints
- Local paths depend on Local Bot API filesystem state.
- Render ephemeral filesystem may lose files after restart/redeploy.
- Persistent disk has single-instance/scaling/deploy trade-offs; do not add one without proof that it is needed.
- Multiple workers are not the same as multiple bot identities.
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

## Same-container process and file-access contract
Local Bot API `getFile` returns a path on its service-local filesystem. Because Backend and Local Bot API run in the same Render container, Backend may access that path directly within the shared ephemeral filesystem; a cross-service streaming relay is not required. Keep the Local Bot API control interface restricted to the container. Run both processes under reliable supervision with separate health checks, graceful shutdown, bounded resource usage, and clear failure handling. Ephemeral paths may disappear on restart/redeploy and must be re-resolved.
