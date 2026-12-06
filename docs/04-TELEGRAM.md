# 04 — Telegram Ecosystem

## Bot roster
| Slot | Name | Planned role |
|---|---|---|
| Bot1 | QR Files Uploader | Upload files into private channel |
| Bot2 | QR Files Provider | Single download-side Provider Bot identity |
| — | Download Worker 1–4 | Four logical concurrent worker slots; not Telegram bot identities |

O-01 is LOCKED: there is one actual QR Files Provider bot identity and four logical concurrent download worker slots. Provider Worker 1–4 are not Telegram bots and do not have separate bot tokens or separate `file_id` namespaces.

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
Telegram `file_id` is unique to an individual bot. Bot1's file_id cannot be used by the single QR Files Provider bot. The Provider Bot must capture and store its own `file_id` from the channel post. `file_unique_id` may identify the same file across bots but cannot be used to download/reuse it.

The selected design uses one Provider Bot identity. That bot must receive each new source-channel post (configure it with the required channel-admin status and subscribe to `channel_post` updates) and capture the `file_id` contained in the update. Store this Provider Bot-specific reference. Bot1's `file_id` and `file_unique_id` are not substitutes for the Provider Bot's downloadable `file_id`.

## Locked Provider architecture — O-01
- Use one actual Telegram Provider Bot identity for download-side access.
- Use four logical concurrent download worker slots behind that identity. The slots share one bot token/identity and the same per-file Provider Bot `file_id`; they are not four separate Telegram bots.
- Do not duplicate Telegram channel posts or source files merely to create one reference per worker.
- Add the Provider Bot to the private source channel with the required administrator status and configure `channel_post` updates. Verify this behavior with an integration test before relying on it in production.
- On each new Bot1 upload/channel post, capture the Provider Bot's own `file_id` and store it as the download reference. Keep Bot1's file ID distinct.
- Use a bounded, configurable worker pool. Four is the initial concurrency target, not a promise of four large simultaneous downloads or 4x throughput.
- A failure of the single Provider Bot identity, credentials, channel access, or its API connectivity affects all four slots. There is no independent provider-bot failover in this architecture.
- Worker-level retries, backpressure, per-process health visibility, and explicit concurrency/resource limits are required. Worker slots may be asynchronous tasks rather than four OS processes; decide implementation details based on measured behavior.

## Channel and indexing
- Create one new private Telegram channel.
- Bot1 has permission to post.
- The single QR Files Provider bot must be added to the channel with the administrator status required to receive `channel_post` updates; grant only the minimum rights needed and do not grant posting rights unless implementation actually requires them.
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
Track Bot1 and the single Provider Bot separately: configured/missing credentials, connectivity, last successful API call, channel-update ingestion, active worker slots (0–4), queue depth, success/failure, last error time, and sanitized error summary. Never display bot tokens.


## Locked Local Bot API deployment boundary
- Local Bot API and Backend run in the same Render service/container as separate processes.
- They share the service-local ephemeral filesystem; Backend can access Local Bot API `getFile` paths directly inside the container.
- No persistent disk. Paths/files may disappear on restart/redeploy and must be re-resolved through Telegram.
- Use reliable process supervision, health checks for both processes, graceful shutdown, and resource/concurrency limits.
- Stream with bounded memory/backpressure; do not create a permanent duplicate archive.


## Locked same-container deployment
Backend and Telegram Local Bot API run as separate processes in the same Render service/container. They share the service-local ephemeral filesystem, so Backend can directly access Local Bot API file paths. No persistent disk and no cross-service relay. Use process supervision, per-process health checks, graceful shutdown, and bounded resource/concurrency settings; re-resolve paths after restarts.


## Approved upload size — D-05
The fixed maximum uploaded file payload is exactly 2,000,000,000 bytes (2000 MB using decimal units; not 2 GiB / 2,147,483,648 bytes). Telegram Local Bot API's documented 2000 MB capability is one prerequisite only; the complete Android → Render → Local Bot API → Telegram path must be tested under the selected Render plan before reliable 2 GB support is claimed.


## Approved webhook and Provider Bot recovery policy
- Authenticate webhook requests using the configured Telegram webhook secret.
- Persist unique `update_id` and make ingestion idempotent before file-registration side effects. Duplicate updates must not create duplicate file/QR records.
- Retry only transient Provider Bot/API/network errors, maximum three attempts per job, with configurable exponential backoff and jitter (initial target delays 1s, 2s, 4s).
- Permanent errors such as deleted source messages, invalid file references or revoked channel access fail without blind retries.
- After retry exhaustion, expose a sanitized unavailable/failed state. The single Provider Bot outage affects all four worker slots; independent bot failover is not part of O-01.
- Keep worker slots bounded and observable. Four Telegram retrieval workers are separate from HTTP active-stream limits.

## Bot1 upload retry and duplicate-post protection — Q13 (LOCKED)

- Before retrying a failed or uncertain upload, inspect/reconcile the private channel state using the upload job's durable correlation data and available Telegram update/message evidence.
- If the original post succeeded but the acknowledgement was lost, complete registration from the reconciled post instead of posting the file again.
- Retry only transient failures and allow at most three total attempts per upload job. Permanent failures stop without blind retries.
- Keep upload-side Bot1 retry semantics separate from Provider Bot download-side D-06 retry behavior.
- Reconciliation and retry handling must be idempotent; persist enough job/update/message correlation to survive process restarts. Do not assume a retry is safe merely because the client timed out.
