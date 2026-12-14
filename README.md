# Hi, I'm Daniel Arnaut

I'm 20, self-taught, and based in **Lillehammer, Norway (CET)**. I genuinely love learning how hard things work, breaking assumptions, and building tools that don't fail quietly.

- **Portfolio & interactive demos:** [daniel-arnaut.pages.dev](https://daniel-arnaut.pages.dev)
- **Live streaming platform (~24 active streamers):** [nexus.xaro.workers.dev](https://nexus.xaro.workers.dev)
- **LinkedIn:** [linkedin.com/in/daniel-arnaut-036144455](https://www.linkedin.com/in/daniel-arnaut-036144455/)
- **Availability:** Authorised to work in Norway (on-site / hybrid) · Open to EU / Global remote · Available full-time weekdays on short notice.

## A Bit About Me

- **How I got hooked:** I grew up building and fixing dozens of PCs with my dad, and later wrote small automation and chat utilities that spread organically across game servers with 1,000+ players.
- **Early AI roots:** I fell into AI back in the earliest GPT days, stitching 100-line generated snippets into little tools just to see what worked. Later, when early vision models couldn't read market charts well, I spent weeks hand-drawing chart examples and testing them until their accuracy actually held up.
- **How I learn & compete:** I start by building a solid base, test a lot, mix ideas into my own style, and stay disciplined. That's how I taught myself English in 4 years (while picking up Norwegian and learning Mandarin) and how I reached **Peak Challenger** in League of Legends through reading people, staying locked-in on everything happening at once, and making fast calls under pressure.
- **Any stack, any tool:** I'm not tied to one language or database. AI handles the syntax while I own the architecture, data boundaries, edge cases, and tests, so I pick up whatever stack a team runs quickly.

## How I Work With AI

- **AI writes and patches the code; I decide what is allowed to ship.**
- **Large-dataset & market mindset:** I work across 4 to 5 years of historical market data plus live feeds in one place, grounded in human psychology and going against the crowd (since most news just narrates what already happened), learning from past mistakes while steering AI with manual checks and tests.
- **Security & data boundaries:** Company code, credentials and private data never leave approved tools or environments.
- **Happy to walk through anything live:** Open any repo or project on a call and I'll gladly explain how the pieces connect, why each guard is there, and how I test and debug issues with my AI workflow.

## Open-Source Proof Repos (Green CI, Zero External Dependencies)

| Repository | What It Proves | Verification |
| --- | --- | --- |
| [**market-psychology-risk-lab**](https://github.com/XaroDXC/market-psychology-risk-lab) | Synthetic crowd-psychology & news-lag regime lab, exact `Decimal` risk sizing, persistent drawdown kill-switch, sealed OOS vault & zero-look-ahead causality proofs | [![CI](https://github.com/XaroDXC/market-psychology-risk-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/market-psychology-risk-lab/actions/workflows/ci.yml) · 43 tests · [Failure Analysis](https://github.com/XaroDXC/market-psychology-risk-lab/blob/main/FAILURE_ANALYSIS.md) |
| [**event-inbox-ledger**](https://github.com/XaroDXC/event-inbox-ledger) | Crash-safe append-only event inbox, idempotency conflict isolation, exact round-down risk math & SHA-256 release gate | [![CI](https://github.com/XaroDXC/event-inbox-ledger/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/event-inbox-ledger/actions/workflows/ci.yml) · 14 tests · [ADR-001](https://github.com/XaroDXC/event-inbox-ledger/blob/main/docs/ADR-001.md) · [Fault Drill](https://github.com/XaroDXC/event-inbox-ledger/blob/main/docs/FAULT-DRILL-001.md) |
| [**fail-closed-eval-kit**](https://github.com/XaroDXC/fail-closed-eval-kit) | Offline eval comparing single-model output, dual-model agreement & plain-code guards on locked holdouts (including shared-error disclosure) | [![CI](https://github.com/XaroDXC/fail-closed-eval-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/fail-closed-eval-kit/actions/workflows/ci.yml) · Exact holdout fractions |
| [**rank-tracker**](https://github.com/XaroDXC/rank-tracker) | Canonical rank-state, peak-tier & session LP delta engine extracted from XARO Nexus | [![CI](https://github.com/XaroDXC/rank-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/rank-tracker/actions/workflows/ci.yml) · 18 unit tests |

## Things I've Built (Problem -> Result)

| Project | Problem Solved | Result |
| --- | --- | --- |
| **Self-Learning Market Pipeline & Strategy Bots** *(private · ongoing)* | Noisy feeds, silent message edits & unverified AI reads corrupt downstream decisions | Works across 4 to 5 years of historical data plus live feeds around crowd psychology and going against the majority: distils posts, scores ideas by probability, double-checks with two rival models + plain code, learns from mistakes and enforces exact max-loss caps |
| **XARO Nexus** *(live web platform)* | Streamers had to juggle bots, hit rate limits & restart OBS just to tweak overlays | Live edge platform serving ~24 active streamers with zero-login overlay editing and instant Twitch/Discord sync |
| **Multi-Venue Restaurant Platform & Live Demo** *(edge web app)* | Owners waited on a developer for every menu, holiday hour & translation tweak | Visual inline editor, auto NO/EN translation & 1-click 25-version rollback with dark/light storefronts (clickable live demo + admin right inside my portfolio) |
| **XaroFlow Studio v2 (XaroAutoClicker)** *(Windows desktop app)* | Rigid clickers break across windows, DPI scales, layouts or popups in apps & games | Smart universal desktop, QA & game workflow automation studio with HWND+PID window binding, pixel/OCR triggers, linear flow builder, hardware scancodes & 263 automated tests |
| **AoE2:DE Live Learning Helper** *(Windows local OCR)* | Learning tight build orders in a live match is tough when cloud overlays lag or steal game focus | Local ~16 ms on-device OCR coaching overlay with build-order guidance, `--demo` live sandbox, zero cloud calls & zero focus theft |
| **Offline Language Dictionary** *(Android app)* | Paid language apps optimize for keeping you hooked longer instead of teaching you optimally, and stall offline | Built around my own unique learning method: distraction-free offline fuzzy lookup (100% exact / 89.7% typo recall on 195-query eval) + in-messenger translation |
