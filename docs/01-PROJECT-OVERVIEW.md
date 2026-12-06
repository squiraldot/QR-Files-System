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
One QR Files Provider Bot identity resolves Telegram file references for four logical concurrent worker slots and provides the source stream to the Render gateway. The slots share one bot identity and do not represent separate Telegram bots.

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
- QR Admin signs in directly with Supabase Auth using email and password. Supabase verifies credentials and issues/refreshes/revokes its own session tokens. The approved initial admin policy is password-only; do not add an MFA enrollment/challenge flow unless separately approved.
- Use the official Supabase Flutter Auth client. Persist its session securely using Android Keystore-backed secure storage (a secure storage adapter); never persist the password or put session secrets in ordinary preferences.
- Logout calls Supabase Auth sign-out and clears local session material.
- Render does not verify passwords, generate its own admin access/refresh tokens, rotate custom refresh tokens, or maintain custom admin session families. It must verify Supabase-issued access JWTs using the project's asymmetric signing keys through Supabase JWKS, including signature, accepted algorithm, issuer, audience and expiry. It authorizes only explicitly provisioned admin identities by matching the JWT subject UUID to a server-side Render environment allowlist. The allowlist is authorization configuration, not a second authentication system.
- Never trust user-editable `user_metadata` for admin authorization. The approved authorization source is exclusively the server-side Render environment allowlist of provisioned Supabase Auth user UUIDs; do not substitute JWT metadata claims.
- Supabase Auth owns refresh-token rotation and session lifecycle. Use the project's default Supabase session policy: do not add custom session tables, custom signed refresh-token logic, replay detection, inactivity/max-lifetime overrides, or single-device enforcement in the application. Multiple sessions/devices remain governed by Supabase defaults.
- Keep Supabase service-role/secret keys on Render only. QR Admin uses only the appropriate public/publishable Supabase key; a public key is not an authorization control. Database access is backend-only: the app must not directly read/write application tables; Render performs verified-admin authorization and database operations. Keep RLS enabled and correctly scoped.
- Keep backend admin endpoints protected by verified Supabase identity plus explicit admin authorization. RLS must still be enabled and correctly scoped; authenticated status alone does not grant access to every row.
- This replaces the former custom Render authentication design. No custom session policy is layered over Supabase Auth.

## End-to-end journey
1. Admin signs in on the QR Admin Login page; Supabase Auth verifies the manually provisioned credentials and issues its session.
2. Admin selects a file on Android; the file remains selected locally.
3. QR Admin sends only the filename to Render for a preflight check. The app displays **Verifying** while Render checks the filename against registered files and active upload reservations in Supabase. No file bytes are transferred during this step.
4. If a matching filename exists, the backend rejects the upload as a duplicate and QR Admin shows a clear duplicate-filename warning. If no match exists, the backend atomically reserves that filename; only then does the app display **Uploading** and begin sending file bytes.
5. Render streams the file to the private Telegram channel through Bot1 and the Local Bot API, without buffering the entire file in RAM.
6. Successful Telegram posting is registered in Supabase and the filename reservation is finalized as the registered file.
7. Backend creates a unique public file code and QR destination.
8. QR image is generated and stored in the private qr-codes bucket.
9. Admin views and shares the QR image from QR Admin.
10. Visitor scans QR and opens QR Sharing file-detail page.
11. Website fetches safe metadata from Render.
12. Get this File creates a fresh random one-time token with 30-second TTL.
13. Visitor clicks Download and sees a confirmation explaining the transfer is non-resumable.
14. Cancel does not consume the token; expiry continues.
15. Confirm calls Render download gateway.
16. Backend atomically consumes token and streams the file from Telegram/Local Bot API through Render.
17. Range/resume requests are rejected. Interrupted transfer requires a new token.
18. Download result is logged for analytics without storing raw token.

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
