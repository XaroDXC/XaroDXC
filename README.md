# Hi, I'm Daniel Arnaut

I'm 20, self-taught, and based in **Lillehammer, Norway (CET)**. I genuinely love learning how hard things work, breaking assumptions, and building tools that don't fail quietly.

- **Portfolio & interactive demos:** [daniel-arnaut.pages.dev](https://daniel-arnaut.pages.dev)
- **Live streaming platform (~24 active streamers):** [nexus.xaro.workers.dev](https://nexus.xaro.workers.dev)
- **LinkedIn:** [linkedin.com/in/daniel-arnaut-036144455](https://www.linkedin.com/in/daniel-arnaut-036144455/)
- **Availability:** Authorised to work in Norway (on-site / hybrid) · Open to EU / Global remote · Available full-time weekdays on short notice.

## A Bit About Me

- **How I got hooked:** I grew up building and fixing dozens of PCs with my dad, and later wrote small automation and chat utilities that spread organically across game servers with 1,000+ players.
- **Early AI roots:** I fell into AI back in the earliest GPT days, stitching 100-line generated snippets into little tools just to see what worked. Later, when early vision models couldn't read market charts well, I spent weeks hand-drawing chart examples and testing them until their accuracy actually held up.
- **How I learn & compete:** I start by building a solid base, test a lot, mix ideas into my own style, and stay disciplined. That's how I taught myself English in 4 years while picking up Norwegian and starting Mandarin, and how I reached **Peak Challenger** in League of Legends through reading people, staying locked in on everything happening at once, and making fast calls under pressure.
- **Any stack, any tool:** I'm not tied to one language or database. AI handles the syntax while I own the architecture, data boundaries, edge cases, and tests, so I pick up whatever stack a team runs quickly.

## How I Work With AI

- **AI writes and patches the code, and I decide what is allowed to ship.**
- **Blind cross-family review:** When one AI family writes a money-facing or state-critical module, a different AI family reviews it cold without seeing the author's summary and tries to break it with failing tests.
- **Security & data boundaries:** Company code, credentials, and private data never leave approved tools or environments.
- **Happy to walk through anything live:** Open any repo or project on a call and I'll gladly explain how the pieces connect, why each guard is there, and how I test and debug issues with my AI workflow.

## Flagship Personal Project: Adaptive Market Psychology & Risk System (Private Core + Public Proof Labs)

This is the project I have spent the most time on, starting back before AI models could even read a chart image. When early vision models kept misreading price zones, I spent weeks hand-drawing chart examples and testing them until they stopped guessing. Today it runs as a full end-to-end market research, risk, and execution system across 4 to 5 years of historical market data plus live multi-exchange feeds.

**Why I built it this way:**
- Most market headlines explain what already happened, while price moves on positioning, crowd traps, and forced liquidations.
- Backtests lie easily. History is only allowed to reject weak ideas under double friction, mirror tests, and random-day controls, never to overfit parameters. Real forward testing on live paper books is the actual exam.
- Risk protection comes before any entry signal.

**What the system actually does under the hood:**
1. **Crash-safe multi-source intake & versioned ledger:** Captures messy text and chart feeds into an append-only store, tracks every edit and version, and stops cleanly instead of silently processing half-captured data.
2. **Dual-model reading + plain code checks:** Two rival AI families read unstructured setups independently, and plain Python code validates every price level, stop geometry, and field before anything moves forward.
3. **Personal crowd-psychology & liquidity playbooks:** Five structural liquidity-trap patterns (order-block retests, failed-breakout breakers, stop-hunt wick sweeps, expansion candles, and S/R flips) plus live derivatives signals (liquidation cascades, cross-exchange dislocations, funding and open-interest crowding), all tested against mirror and random-day controls.
4. **Exchange-agnostic data & execution layer:** Built around a clean venue adapter so strategies run on Binance Futures today and plug into other venues without rewriting strategy logic, alongside a real-time dual-exchange public derivatives collector with clock-skew compensation and explicit gap detection.
5. **Two-basket progressive risk engine:** Separates a protected reserve floor from active working capital, rounds every position size down with exact `Decimal` math, applies a smooth drawdown brake, and only lets risk step up using closed realized profit, never floating paper gains.
6. **9-gate live safety wall & dual monitoring UI:** Before real money is ever enabled, code must pass nine hard gates including exchange-side stop placement before cancel, idempotent order IDs, isolated-margin and hedge-mode pre-entry checks, orphan-order cleanup, and a Telegram panic switch. Live state, active pending limit orders, and "What-If" scenarios are monitored across an Electron desktop app and a Cloudflare-hosted Telegram Mini App.

Public, sanitized pieces of this architecture live across [**market-psychology-risk-lab**](https://github.com/XaroDXC/market-psychology-risk-lab), [**event-inbox-ledger**](https://github.com/XaroDXC/event-inbox-ledger), and [**fail-closed-eval-kit**](https://github.com/XaroDXC/fail-closed-eval-kit) on GitHub.

## Open-Source Proof Repos (Green CI, Zero External Dependencies)

| Repository | What It Proves | Verification |
| --- | --- | --- |
| [**market-psychology-risk-lab**](https://github.com/XaroDXC/market-psychology-risk-lab) | 5 personal liquidity-psychology playbooks with mirror & random-day controls, two-basket progressive `Decimal` risk engine, universal `VenueAdapter`, immutable trial pre-registration registry, forward-first derivatives veto harness & 9-gate live safety spec | [![CI](https://github.com/XaroDXC/market-psychology-risk-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/market-psychology-risk-lab/actions/workflows/ci.yml) · 79 tests · [9 Safety Gates](https://github.com/XaroDXC/market-psychology-risk-lab/blob/main/docs/LIVE_9_GATES.md) · [Failure Analysis](https://github.com/XaroDXC/market-psychology-risk-lab/blob/main/FAILURE_ANALYSIS.md) |
| [**event-inbox-ledger**](https://github.com/XaroDXC/event-inbox-ledger) | Crash-safe append-only event inbox, idempotency conflict isolation, exact round-down risk math & SHA-256 release gate | [![CI](https://github.com/XaroDXC/event-inbox-ledger/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/event-inbox-ledger/actions/workflows/ci.yml) · 14 tests · [ADR-001](https://github.com/XaroDXC/event-inbox-ledger/blob/main/docs/ADR-001.md) · [Fault Drill](https://github.com/XaroDXC/event-inbox-ledger/blob/main/docs/FAULT-DRILL-001.md) |
| [**fail-closed-eval-kit**](https://github.com/XaroDXC/fail-closed-eval-kit) | Offline eval comparing single-model output, dual-model agreement & plain-code guards on locked holdouts including shared-error disclosure | [![CI](https://github.com/XaroDXC/fail-closed-eval-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/fail-closed-eval-kit/actions/workflows/ci.yml) · Exact holdout fractions |
| [**rank-tracker**](https://github.com/XaroDXC/rank-tracker) | Canonical rank-state, peak-tier & session LP delta engine extracted from XARO Nexus | [![CI](https://github.com/XaroDXC/rank-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/XaroDXC/rank-tracker/actions/workflows/ci.yml) · 18 unit tests |

## Things I've Built (Problem -> Result)

| Project | Problem Solved | Result |
| --- | --- | --- |
| **Adaptive Market Psychology & Risk System** *(private · ongoing)* | Noisy feeds, silent message edits, overfit backtests, and unverified AI reads corrupt real decisions | 4 to 5 years of history + live multi-exchange feeds, 5 liquidity playbooks with mirror & random-day vetoes, two-basket `Decimal` risk engine, immutable pre-registered trials, 9 live safety gates, and synced Desktop + Telegram Mini UI |
| **XARO Nexus** *(live web platform)* | Streamers had to juggle bots, hit rate limits, and restart OBS just to tweak overlays | Live edge platform serving ~24 active streamers with zero-login overlay editing and instant Twitch/Discord sync |
| **Multi-Venue Restaurant Platform & Live Demo** *(edge web app)* | Owners waited on a developer for every menu, holiday hour, and translation tweak | Visual inline editor, auto NO/EN translation, and 1-click 25-version rollback with dark/light storefronts, clickable live demo + admin right inside my portfolio |
| **XaroFlow Studio (XaroAutoClicker)** *(Windows desktop app)* | Rigid clickers break across windows, DPI scales, layouts, or popups in apps and games | Smart universal desktop, QA, and game workflow automation studio with window binding, pixel/OCR triggers, linear flow builder, hardware scancodes, and 263 automated tests |
| **AoE2:DE Live Learning Helper** *(Windows local OCR)* | Learning tight build orders in a live match is tough when cloud overlays lag or steal game focus | Local ~16 ms on-device OCR coaching overlay with build-order guidance, `--demo` live sandbox, zero cloud calls, and zero focus theft |
| **Offline Language Dictionary** *(Android app)* | Paid language apps optimize for keeping you hooked longer instead of teaching you optimally, and stall offline | Built around my own unique learning method: distraction-free offline fuzzy lookup with 100% exact / 89.7% typo recall on 195-query eval + in-messenger translation |
