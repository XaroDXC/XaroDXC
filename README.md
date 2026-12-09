### Daniel Arnaut · Lillehammer, Norway (CET)

I architect AI-assisted systems that are **not allowed to be wrong quietly**.

AI drafts code across whichever stack fits the problem. I own the architecture, data routines, fail-closed invariants, multi-provider blind arenas (`Author != Reviewer` across Claude, Codex and Gemini), and deterministic verification gates.

[Interactive Portfolio & Live Demos](https://daniel-arnaut.pages.dev) · [XARO Nexus Live](https://nexus.xaro.workers.dev) · [LinkedIn](https://www.linkedin.com/in/daniel-arnaut-036144455/)

---

### Shipped Systems (Pain Solved -> User Outcome)

| System | Pain Solved | Outcome & Proof |
| :--- | :--- | :--- |
| **Market Event Pipeline & Trading Rules Engine**<br>`Python · SQLite · Cloudflare Workers` | Noisy, edited feeds and silent single-LLM parsing errors corrupt downstream state and risk sizing. | 12 fail-closed stages: append-only SHA-256 SQLite ledger, dual-model comparator, exact `Decimal` risk-first sizing, Desktop + Telegram Mini App sync, 250+ test modules, mutation tests & 196 SHA-256 verified installs *(paper & sim data)*. |
| **[XARO Nexus](https://nexus.xaro.workers.dev)**<br>`TypeScript · Workers · D1 · KV · DO` | Streamers juggle fragile multi-bot setups, hit Riot/Cloudflare rate limits, and restart OBS to change overlays. | **~24 active streamers** customize **~24 live OBS overlay looks** in a web studio with zero OBS restarts, auto scene/anti-snipe covers, and instant Twitch/Discord sync from one canonical edge root. |
| **AoE2:DE Local OCR Tactical Overlay**<br>`Python · Windows 11 WinRT OCR` | Cloud coaching tools add latency, steal game focus, and risk leaking private overlays on stream. | Local ~16 ms RU+EN WinRT OCR build-order guidance with zero cloud calls, zero focus theft, and fail-closed `WDA_EXCLUDEFROMCAPTURE` protection. |
| **Offline Language-Learning Dictionary**<br>`React Native · Expo · SQLite FTS5 · Kotlin` | Cloud dictionaries stall offline and break on rough phonetics, typos, or mixed scripts. | Sub-millisecond offline fuzzy lookup (**100% exact / 89.7% typo recall** on a 195-query eval) plus a native Kotlin Accessibility in-messenger translator. |
| **Zero-CMS Bilingual Website & Editor**<br>`Cloudflare Workers · KV · Workers AI` | Small businesses wait on developers or break layouts just to update bilingual hours or notices. | Non-technical owners publish live NO/EN updates in seconds with AI translation, HMAC-SHA256 + CSRF auth, and 1-click 25-version immutable rollback. |
| **XaroAutoClicker**<br>`Python · Win32 SendInput · CustomTkinter` | Runaway macros lock out the mouse, stall under UAC prompts, or break across keyboard layouts. | Hardware-scancode playback, visual `F8` click-route builder, 7-layer instant take-back-control stops (2 s `Esc`, corner failsafe, UAC/lock halt), and 220+ automated tests. |

---

### Public Code Samples

- **[event-inbox-ledger](https://github.com/XaroDXC/event-inbox-ledger)** (`Python 3.11+`, stdlib only, 7 unit tests): append-only SHA-256 SQLite inbox (`v1 -> v2` edit preservation), exact `Decimal` risk-first position sizing, and byte-exact SHA-256 release gate.
- **[rank-tracker](https://github.com/XaroDXC/rank-tracker)** (`TypeScript`, Node 24, 18 unit tests): canonical rank-state, peak-tier and session LP delta engine extracted from XARO Nexus.

---

### Working Stack

`Python` · `TypeScript` · `SQL` · `SQLite (FTS5)` · `Cloudflare Workers (D1 / KV / DO / AI)` · `React Native` · `Kotlin` · `Git` · `Claude Code` · `Codex` · `Gemini`

English (fluent) · Ukrainian & Russian (native) · Norwegian (daily working language) · Mandarin (learning) · Peak Challenger (League of Legends)
