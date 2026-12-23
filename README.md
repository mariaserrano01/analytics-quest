# Analytics Quest

**An iPhone Home Screen study game for marketing analytics — designed, specified, and shipped with AI assistance.**

Analytics Quest turns the moments that would become unplanned scrolling into short, deliberate practice: a widget on the Home Screen asks one analytical question at a time — marketing analytics, SQL, Python, R, and AI-agent engineering — and a companion review view teaches the trap behind each answer.

> Built by [Maria Serrano](https://github.com/mariaserrano01) (MS Marketing, UT Austin McCombs) as a personal learning product, from product spec to a working app installed on her own iPhone. This repository is the **showcase**: the case study, design exploration, validation evidence, and a labeled sample of the content system.

## What it does

- **Home Screen widget** (iOS, via Scriptable): one concise challenge, streak hearts, an XP level bar, and the next confirmed assessment countdown — in an arcade-terminal visual style.
- **Review flow**: answer, grade yourself (or get objective checking on numeric questions), learn the trap, and feed a local spaced-repetition scheduler. Code exercises render in a syntax-colored mini editor.
- **Formula Vault**: the core marketing equations (revenue, CTR, ROAS, elasticity, CLV, OLS, log-odds, k-means…) tracked by honest keep-state — kept / learning / new — based on real review history.
- **Exam mode**: per-assessment countdown and readiness, scoped practice, and explicit data-freshness flags. No invented dates, ever.

## Design principles

1. **Honest status everywhere.** The app never claims more than its data supports: demo content is labeled DEMO, unverified exam dates are flagged, readiness is computed from actual reviews.
2. **Deterministic daily play.** Content generation (AI-assisted) is separated from daily scheduling (local, offline, reproducible) — no model call per card.
3. **Finite sessions.** The game supports intentional study; engagement is not optimized for time spent.
4. **Privacy by default.** Calendar access is read-only and minimal; no course material, credentials, or personal records leave the device — or appear in this repository.

## What's in this repo

| Path | What it shows |
|---|---|
| `docs/CASE_STUDY.md` | The product case study: problem, architecture, design tradeoffs, evaluation plan |
| `docs/TEST_REPORT.md` | Validation evidence: 48-assertion logic suite, schema validation, render checks |
| `design/Design_Options_Dark.html` | The three dark design directions explored (option 1, "Arcade Terminal", shipped) |
| `content/Formula_Deck.json` | A labeled sample deck (10 generic formula cards) showing the validated content schema |

The full implementation (single-file Scriptable app with a pure, unit-tested core), the complete specification package, and the full card decks are intentionally not published. Ask if you'd like a walkthrough.

## Process

Specified first (schema, acceptance tests, honest-status rules), then built and validated with [Claude Code](https://claude.com/claude-code): 48/48 core assertions passing, content schema validation, and real-WebKit render checks before anything shipped to the phone. The case study documents which decisions were the author's and which components were AI-generated.

---

© 2026 María Camila Serrano López. All rights reserved. This repository is a portfolio showcase: you may view it, but you may not copy, reuse, modify or redistribute its code, text, content, design or methods without written permission. See [LICENSE](LICENSE).
