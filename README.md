<a href="README.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/gb.svg" width="24" alt="English"> <b>English</b></a> &nbsp;|&nbsp; <a href="README.es.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/es.svg" width="24" alt="Español"> Español</a> &nbsp;|&nbsp; <a href="README.ca.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/es-ct.svg" width="24" alt="Català"> Català</a>

# AceleraSEO

> The open-source **autonomous SEO strategist**. Not another data dashboard — a decision engine that senses your real rankings, decides the winnable strategy for *your* business, acts, and learns from the results.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Status: Active development](https://img.shields.io/badge/status-active%20development-green.svg)](./docs/ROADMAP.md)

---

## Why this exists

Ahrefs, Semrush and friends are **data libraries**. They hand you 10,000 keywords and a difficulty number, then leave the actual SEO thinking to a human expert. They cost €100–600/month, lock your data in their cloud, and never touch your real performance signals.

**AceleraSEO is the expert, not the library.** It connects to your *own* Google Search Console and GA4, understands your business context, and runs a closed feedback loop:

```
  SENSE  →  DECIDE  →  ACT  →  LEARN  →  (repeat)
```

- **Open source** (MIT) — audit it, extend it, self-host it.
- **Bring-your-own-API-key** — pay-as-you-go for market data instead of fixed subscriptions.
- **Your data stays yours** — runs on your machine / your server.

## What it is NOT (honest scope)

We did the research so you don't chase impossible promises:

- ❌ **It does not own a web-scale backlink index.** Ahrefs spends ~$300M/year on infrastructure (456B pages, 35T backlinks). No open-source project can replicate that. For backlink data, AceleraSEO integrates third-party APIs with *your* key — it does not pretend to be a crawler of the whole web.
- ❌ **It cannot force-index normal pages in Google.** Google's Indexing API only accepts `JobPosting` / `BroadcastEvent`; the URL Inspection API is read-only. Anyone claiming "instant Google indexing for blog posts" is misusing the API (penalty risk).
- ❌ **It does not guarantee "rank #1 fast."** Ranking compounds with authority + time. What AceleraSEO *does* is pick the **battles you can win now** — collapsing time-to-impact by strategy, not magic.

## What it actually does

**Reach** says how you use it today: **UI** = a tab in the dashboard; **API** = implemented,
tested and exposed over HTTP, but with no screen yet; **UI (collect)** = you can connect
Google and run the collection from the **Settings** tab, but the collected data has no
screen yet. Search Console data is shown in the **Rankings** tab, aggregated per query (queries
under a minimum-impressions threshold, 10 by default, are hidden). Giving the remaining rows a UI is slices 4–5 of [docs/PLAN.md](./docs/PLAN.md)
(slices 1–2, connect Google and run SENSE from the UI, are done).

| Layer | Capability | Data source | Reach |
|-------|-----------|-------------|-------|
| **SENSE** | Real ranking, clicks, impressions, position, CTR (16 months) | Google Search Console API | **UI** |
| **SENSE** | Traffic, conversions (GA4 key events), revenue per landing page | GA4 Data API | **UI (collect)** |
| **SENSE** | Conversions per landing page, first-party (no tag, no cookies) | Your WordPress site's own endpoint | **UI (collect)** |
| **SENSE** | Technical audit (schema presence, meta, headings, canonicals, broken links, thin content) | Built-in local crawler | **UI** |
| **SENSE** | Market: volumes, difficulty, competitors | DataForSEO (your key); for competitors only, also the free Brave Search API × your own GSC queries | **UI** |
| **DECIDE** | Business classification + winnable-keyword strategy | LLM reasoning over the above | **UI** |
| **ACT** | Instant indexing on Bing/Yandex/Naver/Seznam/Yep | IndexNow protocol | API |
| **ACT** | Index status per URL, on demand | URL Inspection API (read) | API |
| **ACT** | On-page / content recommendations (human-approved) | Strategy engine | API |
| **LEARN** | Measure real outcome, adjust strategy, loop | GSC + GA4 feedback | API |

Not implemented, despite what earlier versions of this table said: **Core Web Vitals** are
not measured, index-status **monitoring and alerting** does not exist (the check is a
single on-demand call, with no scheduler), and **SerpApi** has a config field but no
adapter. Tracked in [docs/PLAN.md](./docs/PLAN.md).

## The strategy brain

The core differentiator. Given a site, it classifies the situation and adapts:

- **New site, no authority** → geo-local + low-difficulty long-tail (winnable in weeks).
- **High-traffic site** → defend rankings + expand into competitive terms.
- **E-commerce** → transactional intent, product/category optimization.
- **SaaS / blog** → informational funnel + topical authority clusters.

It ranks keywords not by raw volume but by **`intent × volume ÷ difficulty`** relative to *your current authority*.

## Safety first (autonomy guardrails)

An agent rewriting a live business site unsupervised is a liability. AceleraSEO defaults to **`AUTONOMY_MODE=none`** — it *proposes*, you *approve*. Higher autonomy levels are opt-in with hard daily caps.

Logs stay free of secrets: the engine redacts `code`, `state` and any token/key/secret-like query values from uvicorn's access log (e.g. the Google OAuth callback shows `code=[redacted]`), and OAuth exchange failures log only the error type.

## Architecture

Hexagonal (ports & adapters). See [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).

- `apps/engine` — Python (FastAPI) strategy engine + adapters
- `apps/dashboard` — Next.js UI
- `docs/` — architecture, ADRs, API limits research

## Quick start

Requires Docker. **No API keys needed to try it** — the strategy brain falls back to a
keyless mode and still produces a full plan.

```bash
git clone https://github.com/Pep190272/AceleraSEO.git
cd AceleraSEO
cp .env.example .env          # API keys can stay empty to run keyless
# Required: a shared token for the engine's write and paid endpoints (503 without it).
python -c "import secrets; print('ENGINE_API_TOKEN=' + secrets.token_hex(32))" >> .env
docker compose up             # engine → http://localhost:8000  (API docs at /docs)
```

To get the dashboard as well:

```bash
docker compose -f docker-compose.demo.yml up --build
# dashboard → http://localhost:3000   (reads ENGINE_API_TOKEN from .env; refuses to start without it)
```

Open http://localhost:3000, go to **Strategy**, paste a few keywords, and you get a
prioritised plan. Stop it with `docker compose down` (or `docker compose -f docker-compose.demo.yml down`).

This stack is the **shared-demo** configuration (`DEMO_MODE=true` in
`docker-compose.demo.yml`): it runs keyless, the **Settings** tab is read-only, and
connecting Google or running a SENSE collection is refused. Only `ENGINE_API_TOKEN` is read
from `.env`; no other key reaches the engine.

### Your own instance, with the dashboard

To use your own keys and Google account, run the engine from `docker-compose.yml` (it reads
`.env`) and the dashboard with Node.js 22:

```bash
docker compose up -d                                   # engine → http://localhost:8000
cd apps/dashboard
npm install
# the dashboard needs the same token as the engine (ENGINE_URL defaults to http://localhost:8000)
echo "ENGINE_API_TOKEN=<the value in ../../.env>" > .env.local
npm run dev                                            # dashboard → http://localhost:3000
```

Then add your API keys from the **Settings** tab — no file editing — and connect Google
from there.

What each optional key buys you, and what still works without it:
[docs/API-LIMITS.md](./docs/API-LIMITS.md).

## Status

**In active development.** The engine implements the full Sense → Decide → Act → Learn
loop; the dashboard currently exposes Decide (Strategy), competitor analysis, the technical
audit, connecting Google plus running a SENSE collection (Settings), and what ranks and
what is slipping, with the conversions of each query's top page (Rankings). ACT and LEARN
are reachable over the API while their screens are built.

### Conversion sources

SENSE reads conversions per landing page from one source, chosen in Settings → Conversions
(`conversions_source`):

| Value | Reads from | Needs |
|---|---|---|
| `ga4` | GA4 key events | `ga4_property_id` and the Google connection |
| `wordpress` | The site's own endpoint (first-party, no cookies) | `wp_conversions_url` and `wp_conversions_key` |
| `none` | Nothing; conversions are skipped | |

Left empty, it means `ga4` when a GA4 property ID is set and `none` otherwise, so existing
installs keep working. The endpoint contract is in
[docs/plans/first-party-conversions.md](./docs/plans/first-party-conversions.md).

Each collection stores its counts per path and type in `conversion_signals` (GA4 totals as
type `ga4_key_event`). `GET /sense/rankings` adds `conversions` to every row: the
conversions of the query's top page (most clicks in the window) in the latest collection,
or `null` when the source is `none` or nothing has been collected yet. Conversions belong
to pages, not queries, so queries that land on the same page show the same count.

- Honest, per-milestone status: [docs/ROADMAP.md](./docs/ROADMAP.md)
- What gets built next, and in what order: [docs/PLAN.md](./docs/PLAN.md)

## License

MIT — see [LICENSE](./LICENSE).
