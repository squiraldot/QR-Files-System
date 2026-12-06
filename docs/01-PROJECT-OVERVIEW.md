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
Signs in to QR Admin through Supabase Auth; uploads files; browses file and QR catalogs; previews, downloads, and shares QR images; views analytics and system status; customizes dashboard overview widgets.

### Public visitor
Scans a QR code; views public file metadata; requests a temporary download token; confirms the download. No signup or login is required.

### Telegram uploader
Bot1, named QR Files Uploader, posts files into the private channel.

### Telegram provider
Provider bot identity/worker(s) resolve Telegram file references and provide the source stream to the Render gateway. Exact identity topology is OPEN; see 07-DECISIONS.

### Backend
Validates Supabase-issued access JWTs and authorizes provisioned admin identities, validates requests, coordinates Telegram and Supabase, creates QR records and download tokens, streams file data, records analytics, and exposes health information.

## Product surfaces

### QR Admin — Flutter native Android app
Required sections:
- One Login page only; admin accounts are manually provisioned in Supabase Auth. No signup/registration, password reset, or in-app password-change flow.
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

## QR Admin authentication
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

## End-to-end journey
1. Admin signs in on the QR Admin Login page; Supabase Auth verifies the manually provisioned credentials and issues its session.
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
- No public signup or public account system; QR Admin admin accounts are provisioned manually in Supabase Auth.
- No permanent file archive or duplicate file-content cache in Supabase Storage.
- No Vercel file-byte proxy.
- No resumable/range downloads.
- No release APK or Play Store workflow.
- No assumption that owner must use a local machine/emulator to build artifacts.
- Do not invent additional product surfaces or features.

## Platform reality that must not be hidden
Official Telegram Local Bot API mode returns a local filesystem path for downloaded files; it does not behave like the hosted Bot API's one-hour HTTPS file URL. Its internal filesystem handling is unavoidable. The design can avoid a permanent application-managed duplicate archive, but cannot truthfully promise that zero local file bytes are ever written. Render restarts may invalidate paths on ephemeral storage. This must be tested and designed explicitly.
