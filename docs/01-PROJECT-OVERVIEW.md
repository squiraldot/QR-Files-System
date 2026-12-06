# 01 — Project Overview

## Identity
- Project: QR Files System
- Public website: QR Sharing
- Native Android admin app: QR Admin
- GitHub monorepo: https://github.com/squiraldot/QR-Files-System
- Development branch: main only

QR Files System is a Telegram-backed file distribution platform. An administrator uploads a file from QR Admin. The Render backend streams it to Telegram through Bot1 and the official Telegram Local Bot API Server. The backend registers metadata in Supabase, generates a QR code, and stores the QR image in private Supabase Storage. The administrator shares the QR image. Anyone scanning it can open QR Sharing, view safe file metadata, request a fresh temporary download authorization, confirm, and receive the file streamed by Render.

## Actors
### Administrator
Signs in to QR Admin; uploads files; browses file and QR catalogs; previews, downloads, and shares QR images; views analytics and system status; customizes dashboard overview widgets.

### Public visitor
Scans a QR code; views public file metadata; requests a temporary download token; confirms the download. No signup or login is required.

### Telegram uploader
Bot1, named QR Files Uploader, posts files into the private channel.

### Telegram provider
Provider bot identity/worker(s) resolve Telegram file references and provide the source stream to the Render gateway. Exact identity topology is OPEN; see 07-DECISIONS.

### Backend
Authenticates admins, validates requests, coordinates Telegram and Supabase, creates QR records and download tokens, streams file data, records analytics, and exposes health information.

## Product surfaces

### QR Admin — Flutter native Android app
Required sections:
- Login only; no signup.
- Dashboard with configurable overview widgets (add, remove, reorder).
- Upload Files.
- Files: all registered files and complete admin metadata.
- QR Codes: catalog, associated file details, preview, download, share.
- Analytics: download statistics.
- Status: bots, Local Bot API, Supabase DB/Storage, Render, Vercel, GitHub Actions.
- Settings.

It must be a native Flutter app, not a WebView. Only Debug APK artifacts are required. No release APK or Play Store publishing.

### QR Sharing — public website
- Opened from a QR destination.
- Displays safe metadata: filename, size, type, availability status.
- No account required.
- Get this File creates a new token on every request.
- Displays Download action and a confirmation warning.
- Actual file bytes are streamed by Render. Vercel hosts the frontend only and must not proxy file bytes.

## End-to-end journey
1. Admin signs in to QR Admin with credentials verified by backend.
2. Admin selects a file on Android.
3. App streams file to Render; neither app nor backend buffers the entire file in RAM.
4. Backend streams upload to Telegram through Bot1 and Local Bot API.
5. New private-channel post is registered idempotently in Supabase.
6. Backend creates a unique public file code and QR destination.
7. QR image is generated and stored in the private qr-codes bucket.
8. Admin views and shares the QR image from QR Admin.
9. Visitor scans QR and opens QR Sharing file-detail page.
10. Website fetches safe metadata from Render.
11. Get this File creates a fresh random one-time token with 30-second TTL.
12. Visitor clicks Download and sees a confirmation explaining the transfer is non-resumable.
13. Cancel does not consume the token; expiry continues.
14. Confirm calls Render download gateway.
15. Backend atomically consumes token and streams the file from Telegram/Local Bot API through Render.
16. Range/resume requests are rejected. Interrupted transfer requires a new token.
17. Download result is logged for analytics without storing raw token.

## Explicit non-goals
- No historical scan/import of existing Telegram channel content. Only new files are indexed.
- No public Telegram DM file service, search, or delivery.
- No signup or public account system.
- No permanent file archive or duplicate file-content cache in Supabase Storage.
- No Vercel file-byte proxy.
- No resumable/range downloads.
- No release APK or Play Store workflow.
- No assumption that owner must use a local machine/emulator to build artifacts.
- Do not invent additional product surfaces or features.

## Platform reality that must not be hidden
Official Telegram Local Bot API mode returns a local filesystem path for downloaded files; it does not behave like the hosted Bot API's one-hour HTTPS file URL. Its internal filesystem handling is unavoidable. The design can avoid a permanent application-managed duplicate archive, but cannot truthfully promise that zero local file bytes are ever written. Render restarts may invalidate paths on ephemeral storage. This must be tested and designed explicitly.
