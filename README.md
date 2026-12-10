# Daniel Arnaut

Independent full-stack, backend, edge & AI verification builder based in **Lillehammer, Norway (CET)**.

- **Portfolio & interactive demos:** [daniel-arnaut.pages.dev](https://daniel-arnaut.pages.dev)
- **Live edge service (~24 active streamers):** [nexus.xaro.workers.dev](https://nexus.xaro.workers.dev)
- **LinkedIn:** [linkedin.com/in/daniel-arnaut-036144455](https://www.linkedin.com/in/daniel-arnaut-036144455/)
- **AI & learning roots:** Genuinely loves learning and hitting hard goals. Deeply into AI since the earliest GPT days (starting by stitching ~100-line generated chunks into working tools, then spending weeks hand-drawing chart examples to calibrate early vision models). Method: research a solid foundation -> disciplined practice -> invent original hybrid approaches. Energized by testing, breaking and building real systems.
- **Hardware & early craft:** Built and repaired dozens of PCs alongside his dad since childhood; wrote small Python workflow, macro and chat/inventory utilities that spread organically across community game servers with 1,000+ players. Reached peak Challenger in League of Legends through reading human psychology, sustained situational focus (tracking where everything and everyone is in real time), fast decisions in critical moments, error-review loops and tested original styles.
- **Stack & adaptability:** Python, TypeScript/JavaScript, SQL (SQLite WAL/FTS5, Cloudflare D1, Supabase/Postgres), Cloudflare Workers (KV, Durable Objects, Workers AI), Node.js, REST/WebSocket/Webhook APIs, React Native/Expo, Kotlin, Windows Win32/WinRT OCR, GitHub Actions CI. Stack-adaptable: picks up any team language or datastore quickly by owning contracts, invariants, and tests.
- **Work authorization & availability:** Authorised to work in Norway (on-site / hybrid) · Remote (EU / Global) · Available full-time weekdays on short notice.

## How I Work With AI & Data Boundaries

- **AI writes and patches the code; I own the architecture, data flow, edge cases, and verification gates.**
- **Large-dataset workflow & market thesis:** Unifies large multi-source datasets in one place, automating analysis into my own structured decision format while keeping AI on track via manual audits, tuning and tests. Core public market perspective: markets are heavily driven by human psychology, while most news merely narrates what already happened, so pipelines filter reactive noise before scoring ideas.
- **Data boundary:** Proprietary code, credentials, and PII never leave approved boundaries. I work strictly within whatever approved tools and security rules a team sets.
- **Live walkthrough:** Open any project or repo on a call and I will happily walk through how the pieces fit together, why the guards are there, and how I test and debug issues with my AI-assisted workflow.

## Verified Public Repositories (Green CI, Zero External Dependencies)

| Repository | Focus | Verification |
| --- | --- | --- |
| [**event-inbox-ledger**](https://github.com/XaroDXC/event-inbox-ledger) | Transactional append-only event inbox (`BEGIN IMMEDIATE`), `idempotency_key` conflict preservation, exact `Decimal` sizing & SHA-256 release gate | [![CI](https://github.com/XaroDXC/event-inbox-ledger/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/event-inbox-ledger/actions/workflows/ci.yml) · 14 tests · [ADR-001](https://github.com/XaroDXC/event-inbox-ledger/blob/main/docs/ADR-001.md) · [Fault Drill](https://github.com/XaroDXC/event-inbox-ledger/blob/main/docs/FAULT-DRILL-001.md) |
| [**fail-closed-eval-kit**](https://github.com/XaroDXC/fail-closed-eval-kit) | Offline evaluation harness comparing single-model, dual-model agreement & plain-code invariants with SHA-256 holdout checks and correlated-error disclosure | [![CI](https://github.com/XaroDXC/fail-closed-eval-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/fail-closed-eval-kit/actions/workflows/ci.yml) · Exact holdout fractions |
| [**rank-tracker**](https://github.com/XaroDXC/rank-tracker) | Canonical rank-state, peak-tier & session LP delta engine extracted from XARO Nexus | [![CI](https://github.com/XaroDXC/rank-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/rank-tracker/actions/workflows/ci.yml) · 18 Node 24 tests |

## Shipped Systems (Pain Solved -> Outcome)

| System | Pain Solved | Outcome |
| --- | --- | --- |
| **Self-Learning Market Pipeline, Strategy Bots & Exchange Layer** *(private · ongoing · walkthrough on call)* | Noisy feeds, silent message edits & unverified LLM extractions corrupt downstream state | Ongoing adaptive system begun in the pre-vision LLM era (manually drawn chart calibration): post distillation & sorting, metric-driven idea probability scoring, dual-model checks + plain-code invariants, self-learning weight recalibration, exact Decimal risk sizing, isolated strategy bots & idempotent exchange adapter |
| **XARO Nexus** *(live edge service)* | Streamers had to rebuild overlays & restart OBS every game while bots hit Riot rate limits | Live Cloudflare Workers / D1 / KV / Durable Objects platform serving ~24 active streamers (self-reported live telemetry) with zero-login overlays |
| **Multi-Venue Restaurant Platform** *(Cloudflare Workers)* | Staff depended on a developer for every menu, holiday hour & translation update | Live visual editor & 25-version immutable rollback across 5 languages with dark/light storefronts |
| **Offline Language Learning App** *(Android / Kotlin)* | Cloud study apps fail offline & choke on typoed multilingual lookups | Local SQLite FTS5 + trigram search across 29k+ entries & SRS scheduling with deterministic recall checks |
| **Safety-First Windows Input Utility** *(Python / Win32 SendInput)* | Runaway automation scripts lock out desktop control & cross privilege boundaries | Hardware-level failsafes: 2s `Esc` kill switch, corner abort, 100/s hard rate cap & automatic pause on UAC / lock screen (220+ tests) |
