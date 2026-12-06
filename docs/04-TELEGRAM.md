# 04 — Telegram Ecosystem

## Bot roster
| Slot | Name | Planned role |
|---|---|---|
| Bot1 | QR Files Uploader | Upload files into private channel |
| Bot2 | QR Files Provider1 | Provider role |
| Bot3 | QR Files Provider2 | Provider role |
| Bot4 | QR Files Provider3 | Provider role |
| Bot5 | QR Files Provider4 | Provider role |

Names and four provider roles are the current plan. Provider identity topology is OPEN. Do not silently turn four bot identities into one or vice versa.

## Official Local Bot API
Project: https://github.com/tdlib/telegram-bot-api

Documented Local mode characteristics:
- Uploads up to 2000 MB.
- Downloads without the hosted Bot API download-size limit.
- getFile returns an absolute local filesystem path in Local mode.
- Does not provide the hosted Bot API's one-hour HTTPS download URL behavior.
- File handling uses the Local Bot API server's filesystem.

The 2000 MB API capability is not proof of a reliable 2 GB end-to-end Render transfer. Render plan resources, HTTP request limits/timeouts, local disk, network stability, and Telegram behavior all need real tests.

## Bot-specific file identity — critical
Telegram file_id is unique to an individual bot. Bot1's file_id cannot simply be used by Bot2–Bot5. file_unique_id may identify the same file across bots but cannot be used to download/reuse the file.

If four provider bot identities are used, each identity needs its own valid file_id for every file it may serve. This may require additional Telegram sends/copies and increase storage and upload operations. Keep provider-specific references separate in database. Never store Bot1's file_id as if all provider bots can use it.

## Provider topology — OPEN decision
Option A: Four actual provider bot identities. Each has its own Telegram identity and needs a valid per-file reference. Additional channel copies/sends may be necessary. More identity isolation, but increased provisioning/storage/transfer complexity.

Option B: One provider bot identity with four concurrent worker slots/processes. All workers share the same bot identity and its valid file_id. This can provide concurrent processing without duplicating Telegram copies solely for each worker. Worker concurrency and bot identity are separate concepts.

Phase 2 must not finalize provider provisioning until the owner chooses. Scheduler can only select a provider identity that has a valid file reference for the requested file.

## Channel and indexing
- Create one new private Telegram channel.
- Bot1 has permission to post.
- Backend receives channel updates using a secure webhook or deliberately selected polling model.
- Only newly uploaded files after activation are indexed.
- No historical scan, backfill, or importer.
- Do not impose video-only restrictions; the system is a general file sharing platform.
- Store chat ID, message ID, file metadata, and bot-specific references privately.
- Use Telegram update ID and database uniqueness constraints for idempotency.

## Restricted DM behavior
- No normal DM file search or delivery.
- /start in DM may send one restricted-access notice at most once per Telegram user across the entire bot ecosystem.
- Shared database table bot_dm_notices with unique Telegram user ID prevents multiple bots sending duplicate notices.
- Subsequent DMs are ignored.
- No group-based delivery/search surface.
- Notice text may be chosen during implementation, but must not promise unsupported functionality.

## Update processing
- Authenticate webhook using Telegram webhook secret or equivalent.
- Persist update ID uniquely.
- Duplicate update must not create duplicate file, QR, or analytics rows.
- Make retries idempotent.
- Reconcile upload response and asynchronous channel update to avoid duplicate registration.
- Record safe errors and retry state.

## Health
Track configured/missing credentials, connectivity, last successful API call, webhook/polling state, active jobs, success/failure, last error time, and sanitized error summary. Never display bot tokens.


## Locked Local Bot API deployment boundary
- Local Bot API and Backend run in the same Render service/container as separate processes.
- They share the service-local ephemeral filesystem; Backend can access Local Bot API `getFile` paths directly inside the container.
- No persistent disk. Paths/files may disappear on restart/redeploy and must be re-resolved through Telegram.
- Use reliable process supervision, health checks for both processes, graceful shutdown, and resource/concurrency limits.
- Stream with bounded memory/backpressure; do not create a permanent duplicate archive.


## Locked same-container deployment
Backend and Telegram Local Bot API run as separate processes in the same Render service/container. They share the service-local ephemeral filesystem, so Backend can directly access Local Bot API file paths. No persistent disk and no cross-service relay. Use process supervision, per-process health checks, graceful shutdown, and bounded resource/concurrency settings; re-resolve paths after restarts.
