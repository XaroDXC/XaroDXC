# Daniel Arnaut

Independent full-stack, backend, edge & AI verification builder based in **Lillehammer, Norway (CET)**.

- **Portfolio & interactive demos:** [daniel-arnaut.pages.dev](https://daniel-arnaut.pages.dev)
- **Live edge service (~24 active streamers):** [nexus.xaro.workers.dev](https://nexus.xaro.workers.dev)
- **LinkedIn:** [linkedin.com/in/daniel-arnaut-036144455](https://www.linkedin.com/in/daniel-arnaut-036144455/)
- **Stack & adaptability:** Python, TypeScript/JavaScript, SQL (SQLite WAL/FTS5, Cloudflare D1, Supabase/Postgres), Cloudflare Workers (KV, Durable Objects, Workers AI), Node.js, REST/WebSocket/Webhook APIs, React Native/Expo, Kotlin, Windows Win32/WinRT OCR, GitHub Actions CI. Stack-adaptable: picks up any team language or datastore quickly by owning contracts, invariants, and tests.
- **Work authorization & availability:** Authorised to work in Norway (on-site / hybrid) · Remote (EU / Global) · Available full-time weekdays on short notice.

## How I Work With AI & Data Boundaries

- **AI drafts; I own the architecture, invariants, failure modes, diffs, and verification gates.**
- **Enterprise data boundary:** Proprietary code, credentials, and PII never leave approved boundaries. I am comfortable debugging, reviewing, and shipping in restricted or zero-LLM environments.
- **Interview me on this code (no AI):** Pick any file or test in my public repositories on a technical call. I will explain the transaction boundary, inject a failure, and fix it live without AI tools.

## Verified Public Repositories (Green CI, Zero External Dependencies)

| Repository | Focus | Verification |
| --- | --- | --- |
| [**event-inbox-ledger**](https://github.com/XaroDXC/event-inbox-ledger) | Transactional append-only event inbox (`BEGIN IMMEDIATE`), `idempotency_key` conflict preservation, exact `Decimal` sizing & SHA-256 release gate | [![CI](https://github.com/XaroDXC/event-inbox-ledger/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/event-inbox-ledger/actions/workflows/ci.yml) · 14 tests · [ADR-001](https://github.com/XaroDXC/event-inbox-ledger/blob/main/docs/ADR-001.md) · [Fault Drill](https://github.com/XaroDXC/event-inbox-ledger/blob/main/docs/FAULT-DRILL-001.md) |
| [**fail-closed-eval-kit**](https://github.com/XaroDXC/fail-closed-eval-kit) | Offline evaluation harness comparing single-model, dual-model agreement & plain-code invariants with SHA-256 holdout checks and correlated-error disclosure | [![CI](https://github.com/XaroDXC/fail-closed-eval-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/fail-closed-eval-kit/actions/workflows/ci.yml) · Exact holdout fractions |
| [**rank-tracker**](https://github.com/XaroDXC/rank-tracker) | Canonical rank-state, peak-tier & session LP delta engine extracted from XARO Nexus | [![CI](https://github.com/XaroDXC/rank-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/rank-tracker/actions/workflows/ci.yml) · 18 Node 24 tests |

## Shipped Systems (Pain Solved -> Outcome)

| System | Pain Solved | Outcome |
| --- | --- | --- |
| **Multi-Stage Data & Paper-Sim Pipeline** *(private · walkthrough on call)* | Noisy feeds, silent message edits & unverified LLM extractions corrupt downstream state | Append-only SHA-256 SQLite lineage, dual-model agreement + plain-code invariants, paper-only simulation & sealed release manifests |
| **XARO Nexus** *(live edge service)* | Streamers had to rebuild overlays & restart OBS every game while bots hit Riot rate limits | Live Cloudflare Workers / D1 / KV / Durable Objects platform serving ~24 active streamers (self-reported live telemetry) with zero-login overlays |
| **Multi-Venue Restaurant Platform** *(Cloudflare Workers)* | Staff depended on a developer for every menu, holiday hour & translation update | Live visual editor & 25-version immutable rollback across 5 languages with dark/light storefronts |
| **Offline Language Learning App** *(Android / Kotlin)* | Cloud study apps fail offline & choke on typoed multilingual lookups | Local SQLite FTS5 + trigram search across 29k+ entries & SRS scheduling with deterministic recall checks |
| **Safety-First Windows Input Utility** *(Python / Win32 SendInput)* | Runaway automation scripts lock out desktop control & cross privilege boundaries | Hardware-level failsafes: 2s `Esc` kill switch, corner abort, 100/s hard rate cap & automatic pause on UAC / lock screen (220+ tests) |
