# Quantitative Dip-Buying & Market Alert System

An automated quantitative screening and alerting pipeline built with Python and GitHub Actions. It scans a universe of 300+ US equities across multiple intraday windows, identifies empirically validated dip opportunities within confirmed uptrends, and dynamically adapts entry thresholds and position sizing across market regimes.

> **Project Status: Active Production Pipeline (Private Source Code)**  
> This document outlines the system architecture, automation workflow, and state persistence design of the intraday screening pipeline. The historical validation engine for this algorithm is documented in `nasdaq-dip-backtest.md`. Source code is maintained in a private repository.

---

## 📊 Strategy Baseline (10-Year Backtest Reference: 2016 – 2025)

- **Total Return:** +1,175.20% (Final Equity: $127,520.34 / Net PnL: +$117,520.34 on $10,000 initial capital)
- **Sample Size & Edge:** 1,656 closed trades | **Profit Factor:** 1.37 | **Win Rate:** 50.79%
- **Risk-Reward Profile:** Asymmetric risk management with mandatory post-stop-loss cooldown controls (average holding period: 13.5 trading days)

---

## 🏗️ System Architecture

```text
[GitHub Actions Cron (Intraday Schedule)]
       │
       ▼
[Market Session & Holiday Guard] ──► (Skips pre-market & US market holidays)
       │
       ▼
[Batch Market Data (yfinance)] ──► Multi-year daily OHLC ingestion across 300+ tickers
       │
       ▼
[Multi-Tier Screening & Regime State Machine]
 ├─ 1. Secular & Medium-Term Trend Filters
 ├─ 2. Volatility & Liquidity Normalization (Normalized ATR & price quality bounds)
 └─ 3. Market Regime Evaluation (Adaptive entry thresholds across volatility states)
       │
       ▼
[Signal Prioritization & Sizing Engine]
 ├─ Ranks dip candidates by drop severity & enforces post-stop-loss cooldown
 └─ Evaluates dynamic position sizing tiers based on portfolio utilization
       │
       ▼
[State Persistence & SMTP Dispatch]
 ├─ Commits portfolio, regime, cooldown, and sizing states to JSON
 └─ Sends real-time Trade Alerts & Daily Market Summary via Gmail TLS
 ```

---

## 🧠 Core Quantitative Framework & State Machines

### 1. Multi-Tier Trend & Volatility Screening
- **Multi-Timeframe Trend Alignment:** Evaluates long-term structural price progression alongside medium-term momentum checkpoints to restrict screening strictly to confirmed uptrends.
- **Volatility & Liquidity Quality Filter:** Excludes low-priced illiquid stocks and filters out both stagnant and hyper-volatile assets using lagged normalized Average True Range (ATR) bounds.

### 2. Adaptive Market Regime State Machine
- **Systemic Drawdown & Recovery Control:** Incorporates an object-oriented state machine that continuously monitors cross-sectional market breadth and drawdown severity. During systemic market stress, entry thresholds automatically widen to suppress premature entries, progressively recalibrating as verified market recovery signals emerge.

### 3. Execution Monitoring, Cooldown & Dynamic Sizing
- **Asymmetric Exit Monitoring:** Continuously tracks intraday highs, lows, and market opening gaps against asymmetric take-profit and stop-loss targets to trigger timely exit alerts.
- **Post-Stop-Loss Cooldown:** Enforces a mandatory cooldown window (`cooldown_state.json`) before re-entering any ticker exited via stop-loss.
- **Utilization-Based Sizing:** Dynamically adjusts fractional position sizing tiers based on sustained portfolio utilization and market opportunity breadth to optimize capital efficiency during low-volatility regimes.

---

## 🛠️ Tech Stack & Repository Structure

- **Language & Data:** Python 3.11, pandas, numpy, yfinance, zoneinfo
- **Infrastructure & CI/CD:** GitHub Actions (scheduled cron runner + automated state commits)
- **Notification:** Python `smtplib` (Gmail SMTP with STARTTLS)

```text
├── .github/workflows/daily_check.yml  # Scheduled intraday workflow & JSON state sync
├── src/
│   ├── fetcher.py                     # Batch yfinance ingestion, ATR, & trend filters
│   ├── strategy.py                    # Dip/exit evaluators & regime state machines
│   └── notifier.py                    # Gmail TLS alert & daily regime digest formatter
├── config.py                          # Centralized hyperparameters, thresholds, & universe
├── main.py                            # Pipeline orchestrator, holiday guard, & state persistence
├── portfolio.json                     # Active virtual/tracked holdings state
├── crash_state.json                   # Market regime state machine persistence
├── cooldown_state.json                # Post-stop-loss ticker cooldown tracker
├── boost_state.json                   # Portfolio utilization & dynamic sizing state
└── requirements.txt                   # Python dependencies
```

---

*Disclaimer: This project is documented solely for technical portfolio and research demonstration purposes. Nothing in this repository constitutes financial, investment, or trading advice.*