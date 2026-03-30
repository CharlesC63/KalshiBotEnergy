# KalshiBot Energy

**Automated Energy Market Trading on Kalshi — From Weather Bot to Power Analyst**

## Overview

KalshiBot Energy extends the proven architecture of [KalshiBot2.0](https://github.com/CharlesC63/KalshiBot2.0) into Kalshi's energy and gas price markets. It uses the same conviction-based selective trading framework (V4) with energy-specific data feeds, models, and edge sources.

## Trading Strategies

| # | Strategy | Edge Source | SIG Power Analyst Skill |
|---|---|---|---|
| 1 | EIA Report Timing Alpha | Process EIA releases faster than market | Supply/demand data interpretation |
| 2 | Weather-to-Energy Demand Bridge | HDD/CDD → gas demand forecasting | Weather-power nexus |
| 3 | State-Level Geographic Arbitrage | State vs national gas price divergences | Nodal pricing / LMP analysis |
| 4 | Seasonal Cycle Exploitation | Seasonal price patterns + crude-retail lag | Historical pattern analysis |
| 5 | Cross-Market Fair Value Anchor | CME futures → implied retail fair value | Basis / congestion analysis |
| 6 | Volatility Event Trading | Refinery outages, hurricanes, OPEC | Grid reliability / event response |

## Architecture

```
KalshiBotEnergy/
├── src/
│   ├── core/
│   │   ├── client/           # Kalshi REST + WebSocket (from KalshiBot2.0)
│   │   ├── execution/        # Order execution engine (from KalshiBot2.0)
│   │   ├── risk/             # Risk manager (from KalshiBot2.0)
│   │   └── energy/           # NEW — Energy-specific modules
│   │       ├── eia_feed.py           # EIA API v2 client
│   │       ├── gas_price_scraper.py  # AAA gas price feed
│   │       ├── cme_feed.py           # CME delayed data
│   │       ├── pjm_feed.py           # PJM LMP data
│   │       ├── hdd_cdd_model.py      # HDD/CDD calculator
│   │       ├── demand_model.py       # Weather → demand model
│   │       ├── fair_value_model.py   # Crack spread model
│   │       ├── state_spread.py       # Geographic arb engine
│   │       ├── eia_surprise.py       # EIA report alpha
│   │       └── seasonal_model.py     # Seasonal pattern engine
│   ├── v4/                           # V4 conviction framework (adapted)
│   │   ├── energy_strategy.py        # Energy orchestrator
│   │   ├── energy_patterns.py        # 6 energy pattern detectors
│   │   ├── conviction_scorer.py      # Conviction scoring (from KalshiBot2.0)
│   │   ├── trade_filter.py           # 4-layer filter (from KalshiBot2.0)
│   │   ├── position_sizer.py         # Fractional Kelly (from KalshiBot2.0)
│   │   └── risk_controls.py          # Drawdown protocols (from KalshiBot2.0)
│   ├── common/               # Config, types, utilities
│   ├── telegram/             # Alerting (from KalshiBot2.0)
│   ├── dashboard/            # Web dashboard (from KalshiBot2.0)
│   └── backtesting/          # Backtesting engine (from KalshiBot2.0)
├── data/
│   ├── eia_cache/            # Cached EIA reports
│   ├── gas_prices/           # Historical AAA prices
│   ├── energy_training/      # Training dataset
│   └── pjm_lmp/             # PJM LMP history
├── models/                   # Trained ML models
├── scripts/                  # Build dataset, train, backtest scripts
├── tests/                    # Test suite
└── PROJECT_STATE.md          # Single source of truth
```

## Data Sources

| Source | Data | Cost | Update Frequency |
|---|---|---|---|
| EIA API v2 | Gas storage, crude inventory, retail prices, Henry Hub | Free | Weekly |
| PJM Data Miner 2 | Real-time LMPs, load forecasts, generation mix | Free | Hourly |
| AAA Gas Prices | National + state gas prices (settlement source) | Free | Daily |
| Open-Meteo Pro | Temperature forecasts → HDD/CDD | Paid (have key) | Hourly |
| CME Group | WTI futures, Henry Hub nat gas futures | Free (delayed) | Daily |
| NOAA/NWS | Extended forecasts, severe weather | Free | Multiple daily |

## Markets Traded

- **US Gas Prices** — weekly/monthly bracket contracts ($2.2M+ volume)
- **State Gas Prices** — TX, CA, FL, NY geographic contracts
- **WTI Oil** — weekly/monthly range contracts
- **Natural Gas Spot** — yearly high/low
- **Energy Policy** — SPR levels, OPEC decisions

## Development Timeline

| Week | Phase | Focus |
|---|---|---|
| 1-2 | Data Infrastructure | EIA client, AAA scraper, CME feed, PJM feed, HDD/CDD model |
| 3 | Fair Value Models | Crack spread, seasonal, state spread models |
| 4 | Pattern Detectors | EIA surprise, weather-demand, geographic arb, seasonal |
| 5 | ML Training | Feature pipeline, XGBoost model, walk-forward validation |
| 6 | Integration | Energy strategy orchestrator, paper trading mode |
| 7 | Backtesting | Full backtest, Brier scoring, walk-forward validation |
| 8 | Deployment | EC2 deployment, live monitoring, dashboard |

## Setup

```bash
# Clone
git clone https://github.com/CharlesC63/KalshiBotEnergy.git
cd KalshiBotEnergy

# Install dependencies
pip install -r requirements.txt

# Configure
cp .env.example .env
# Add your API keys: KALSHI_API_KEY, EIA_API_KEY, OPEN_METEO_KEY, TELEGRAM_TOKEN

# Run
python -m src.main
```

## Author

Charles Lyding — [charleslyding97@gmail.com](mailto:charleslyding97@gmail.com)
