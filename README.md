# QR Files System

QR Files System is a Telegram-backed file distribution platform with a native Android admin app (QR Admin) and a public QR download website (QR Sharing).

## Documentation

**Start here: [docs/README.md](docs/README.md)**

The docs directory contains the product overview, locked requirements, system architecture, Telegram bot and Local Bot API design, database/storage and API contracts, security requirements, infrastructure/CI/CD plan, nine-phase implementation roadmap, open-decision register, and mandatory AI contributor instructions.

## Important project rules

- Work directly on the GitHub main branch only. Do not create branches or pull requests.
- Render handles backend operations and actual file upload/download streaming.
- Vercel hosts the QR Sharing frontend only; it must not proxy file bytes.
- Supabase stores PostgreSQL metadata and private QR images.
- Telegram Local Bot API Server is part of the intended large-file architecture.
- QR Admin is a native Flutter Android app using Supabase Auth for its single Login page; admin users are manually provisioned and public signup is disabled. Debug APK only.
- Public QR visitors do not need an account.
- Every Get this File request creates a fresh single-use token with a 30-second lifetime.
- Downloads are non-resumable; Range requests are rejected.
- The Supabase path-reference cache is 30 minutes and does not store file contents.
- QR Admin checks the selected filename against Supabase metadata before transferring file bytes; matching filenames are rejected.
- Render and Vercel deployments run automatically from main only after their corresponding CI checks pass.

Read the documentation before implementing or changing behavior. Open architecture decisions are explicitly marked and must not be guessed.
