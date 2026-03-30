# PROJECT_STATE.md — KalshiBot Energy

> **Single source of truth.** Read this at the start of every session. Update at the end of every session.

## Status: Phase 0 — Repository Scaffolding

**Last Updated:** 2026-03-29
**Current Phase:** 0 — Project setup and scaffolding
**Next Phase:** 1 — Data Infrastructure (EIA API client, AAA scraper, CME feed)

## Account Info

- **Kalshi Account:** charleslyding97@gmail.com
- **Balance:** Shared with KalshiBot2.0 weather bot
- **Mode:** Not yet trading — development phase

## API Keys (stored in .env)

- `KALSHI_API_KEY` — Same as KalshiBot2.0
- `EIA_API_KEY` — Need to register at https://www.eia.gov/opendata/register.php
- `OPEN_METEO_KEY` — gD6vnQfpcWz2vLcL (same as weather bot)
- `TELEGRAM_TOKEN` — Same as KalshiBot2.0 (@KalshiHabibi_bot)

## Completed

- [x] Repository created on GitHub (CharlesC63/KalshiBotEnergy)
- [x] Directory structure scaffolded
- [x] README with architecture and development plan
- [x] PROJECT_STATE.md created
- [x] .gitignore, requirements.txt, .env.example
- [x] Initial __init__.py files
- [x] Development plan PDF generated (KalshiBot-Energy-Plan.pdf)

## In Progress

- [ ] Phase 1: Data infrastructure
  - [ ] EIA API v2 client (eia_feed.py)
  - [ ] AAA gas price scraper (gas_price_scraper.py)
  - [ ] CME delayed data feed (cme_feed.py)
  - [ ] PJM Data Miner 2 client (pjm_feed.py)
  - [ ] HDD/CDD calculator (hdd_cdd_model.py)
  - [ ] Build historical training dataset

## Architecture Notes

- Reuse from KalshiBot2.0: client/, execution/, risk/, conviction_scorer, trade_filter, position_sizer, risk_controls, telegram, dashboard, backtesting
- New energy modules in src/core/energy/
- V4 framework adapted in src/v4/energy_strategy.py
- 6 trading strategies (see README)
- Conviction-based selective trading: top 2-3 trades/day

## Markets

### Primary (highest volume)
- US gas prices this month: ~19 markets, $2.26M vol
- US gas prices this week: ~30 markets, $129K vol
- State gas prices: TX, CA, FL, NY

### Secondary
- WTI oil ranges
- Natural gas spot yearly high/low
- SPR levels

### Settlement Sources
- Gas prices → AAA (gasprices.aaa.com)
- Oil → CME WTI settlement
- Natural gas → EIA Henry Hub spot
