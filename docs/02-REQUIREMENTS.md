# 02 — Locked Requirements

This is the binding baseline. If code or platform limitations conflict with it, stop and explain the conflict; do not silently weaken requirements.

## Repository policy
- All source and documentation in one monorepo: squiraldot/QR-Files-System.
- Work directly on main.
- Never create branches, feature branches, release branches, or pull requests.
- Preserve existing approved behavior and inspect repository state before editing.
- ChatGPT GitHub integration is the intended repository workflow.
- GitHub-hosted Actions runners build the Debug APK; local machine/emulator is not a project prerequisite.

## Names
| Component | Name |
|---|---|
| System | QR Files System |
| Website | QR Sharing |
| Android app | QR Admin |
| Bot1 | QR Files Uploader |
| Bot2 | QR Files Provider |
| Worker slots | Download Worker 1–4 (logical concurrency slots, not Telegram bots) |

O-01 is LOCKED: one actual QR Files Provider Telegram bot identity serves download-side file access through four logical concurrent worker slots. Provider Worker 1–4 are not separate bot accounts or token identities.

## Platform responsibility
| Platform | Responsibility | Prohibited responsibility |
|---|---|---|
| GitHub | Monorepo, docs, Actions | Runtime secrets in source |
| Render | One service/container running Backend and Telegram Local Bot API; actual upload/download streaming | Treat ephemeral paths as permanent or assume persistent storage |
| Supabase | PostgreSQL metadata/state and private QR image storage | Public source-file archive |
| Vercel | QR Sharing frontend hosting | File-byte proxy/download gateway |
| Telegram | Private channel and file platform | Expose credentials or internal IDs to public |
| Flutter | Native Android admin client | Embed admin password, service-role key, bot tokens |

## Telegram
- Use official Telegram Local Bot API Server for the intended large-file workflow.
- Local Bot API documentation describes upload support up to 2000 MB and downloads without the hosted Bot API download-size limit. This is not a guarantee that the entire Render deployment can transfer 2 GB; validate end-to-end.
- Create one new private Telegram channel.
- Index only new files after activation; no historical scan/backfill.
- Bot1 uploads files into the channel.
- The single QR Files Provider bot is configured to receive `channel_post` updates from the private channel and stores its own bot-specific `file_id` for each file.
- Four bounded concurrent worker slots use that one Provider Bot identity and its file references to retrieve file bytes for Render streaming.
- A Provider Bot identity or channel-access outage affects all four slots; independent provider-bot failover is not included.
- Four slots are an initial concurrency target, not a guaranteed throughput or 2 GB simultaneous-download commitment; validate against the selected Render plan and Local Bot API.
- No normal bot DM functionality.
- A /start in DM may produce one restricted-access notice per Telegram user across all bots, then ignore further DM messages.
- Public delivery is through QR Sharing, not Telegram chat.

## QR Admin
- Flutter native Android app, not WebView.
- Admin login only; no signup.
- Credentials verified server-side.
- Dashboard, Upload Files, Files, QR Codes, Analytics, Status, Settings.
- Dashboard overview widgets can be added, removed, and reordered.
- Upload selected Android files to private Telegram channel through Bot1 and Render.
- Files catalog shows registered DB files and metadata.
- QR catalog supports preview, download, share.
- Analytics shows download activity.
- Status covers bots, Local Bot API, Supabase, Render, Vercel, GitHub Actions.
- Build Debug APK only. No release APK or Play Store publishing.

## QR Sharing and downloads
- QR opens public file detail page.
- Public metadata: filename, size, type, status; no internal Telegram identifiers.
- No login required.
- Every Get this File request creates a fresh token.
- Token is single-use and expires 30 seconds after creation.
- Confirmation dialog appears before download endpoint is called.
- Cancel does not consume token; token expiry continues.
- Actual file bytes always stream from Render.
- Reject HTTP Range/resume requests.
- Interrupted transfer requires a new Get this File request.
- Explain non-resumable behavior, but do not claim browser/OS pause controls can be disabled.

## Cache and file handling
- Supabase download path/reference cache TTL: 30 minutes.
- Download token TTL: 30 seconds.
- Cache stores access reference/path and metadata only, never full file bytes.
- Do not retain a permanent app-managed file cache/archive.
- Do not copy source files into Supabase Storage.
- Every Get this File request creates a new token even when a path reference is cached.
- Local Bot API's internal temporary filesystem use is unavoidable; do not misrepresent this as zero local storage.
- Detect stale paths after restart/redeploy and resolve them again.

## GitHub Actions
Independent workflows:
- backend-ci.yml: backend lint/type checks/unit tests.
- website-ci.yml: website lint/type checks/build.
- flutter-ci.yml: Dart format/analyze/unit/widget tests.
- debug-apk-build.yml: Debug APK artifact only.
- supabase-migration-check.yml: migration validation; no blind production mutation.
- render-deploy.yml: Render deployment.
- website-deploy.yml: Vercel deployment.

CI is separate from Debug APK artifact generation and deployment. Owner manually smoke-tests Android app, website, Telegram workflow, and end-to-end journey.

## Completion
A phase is complete only when acceptance criteria are met, relevant automated tests pass, security behavior is reviewed, deployment evidence exists where applicable, and manual tests are documented. A successful build alone is not completion.


## Locked technology and deployment decisions
- Render topology: Backend and Telegram Local Bot API run in the same Render service/container.
- Both processes share the same service-local ephemeral filesystem; Backend can access Local Bot API paths within the container.
- No persistent disk. Files may disappear after restart/redeploy, so stale paths must be detected and re-resolved.
- Run both processes with reliable supervision, health checks, graceful shutdown, and explicit resource/concurrency limits.
- Backend framework: Python + FastAPI.
- QR Sharing framework: Next.js, hosted on Vercel.
- Download method: HTTP GET.
- Public QR URL: `https://qrsharing.com/f/{file_code}`.
- File code: cryptographically random opaque code, never sequential or derived from a database ID.
- Analytics, visitor, and download logs: maximum 7-day retention with mandatory automatic cleanup.

GET download tokens are sensitive bearer secrets. Redact token path segments from all logs, use HTTPS, set `Referrer-Policy: no-referrer`, and preserve the 30-second expiry and atomic one-time consumption.


## Additional approved requirements

- **Admin credentials (D-01):** Admin password changes are environment-variable-only. Update the Render-side configured login/password-hash variables; do not add an in-app password-change or self-service reset feature.
- **Duplicate uploads (D-02):** Detect duplicate uploads, warn the admin, and reject the duplicate. Do not create duplicate file or QR records.
- **QR deletion (D-03):** Provide a distinct admin action to delete a QR code. Delete its QR image object and corresponding QR database record. This action must not delete the Telegram original.
- **Telegram original deletion (D-03):** Provide a separate admin action to delete the original Telegram channel file. Permanently delete the linked QR image from the private Supabase `qr-codes` bucket and delete its `qr_codes` database record, along with all database records corresponding to the deleted Telegram source. Do not retain a soft-deleted, disabled/unavailable, tombstone, or orphaned QR record/image. This is the owner's explicitly confirmed deletion cascade.
- **Disabled QR (D-04):** When a disabled QR is opened, the public page displays “QR Code Disable”.
- **Maximum upload size (D-05):** The fixed maximum uploaded file payload is exactly 2,000,000,000 bytes (2000 MB using decimal units; not 2 GiB / 2,147,483,648 bytes). Enforce this same cap consistently at the app/API boundary and during streaming validation. HTTP multipart/request framing overhead is separate from the file-payload limit. This configured cap is not proof of end-to-end performance. Do not advertise reliable 2 GB support until the full Render + Local Bot API upload path passes representative tests.
- **GitHub Actions status (D-09):** Admin Status must show live workflow status and cached status records covering the most recent 7 days. Retention must not exceed the global 7-day ceiling.
