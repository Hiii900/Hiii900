# Quantitative Dip-Buying Strategy & Adaptive Backtest Engine

An automated quantitative trading strategy and backtesting engine developed in Python. It screens a universe of 300+ US tech and growth equities (Nasdaq) to identify statistically significant dip-buying opportunities within confirmed secular uptrends, utilizing an **Adaptive Market Regime State Machine** to mitigate tail-risk drawdowns during systemic market downturns.

> **Project Status: Completed (Private Source Code)**  
> This document outlines the system architecture, risk management framework, and validation methodology of the historical backtesting engine. The underlying algorithm is also integrated into a separate automated alert pipeline (`stock-notifier.md`). Source code is maintained in a private repository.

---

## 📊 Performance Highlights: In-Sample vs. Out-of-Sample

To validate robustness and rule out overfitting, strategy hyperparameters were frozen prior to 2026 and evaluated on completely unseen market data.

### 🔹 10-Year Historical Backtest (2016 – 2025 | In-Sample)
- **Total Return:** **+1,175.20%** (Final Equity: **$127,520.34** / Net PnL: **+$117,520.34** on $10,000 initial capital)
- **Trade Count:** 1,656 closed trades (Statistically robust sample size)
- **Profit Factor:** **1.37** (Win Rate: **50.79%** — 841 TP vs. 815 SL)
- **Risk-Reward:** Asymmetric risk management with mandatory post-stop-loss cooldown controls to prevent premature re-entries.
- **Average Holding Period:** 13.5 days (TP trades: 15.4 days / SL trades: 11.5 days).

![10-Year Backtest Performance](./assets/backtest_result_quarterly_trend.png)

*The dual-panel visual illustrates 10-year compounding portfolio value progression against cash reserve requirements (top) alongside actual capped holdings vs. unconstrained opportunity capacity peaking at 58 stocks (bottom).*

### 🔹 2026 Out-of-Sample Forward Validation (Jan 2026 – Nov 2026 | Unseen Data)
- **Total Return:** **+7.26%** (Final Equity: **$10,726.35** / Net PnL: **+$726.35** on $10,000 initial capital)
- **Trade Count:** 193 closed trades across 229 trading days
- **Profit Factor:** **1.08** (Win Rate: **44.56%** — 86 TP vs. 107 SL)
- **Average Holding Period:** 8.2 days (TP trades: 10.3 days / SL trades: 6.5 days)
- **Regime Resilience:** Despite elevated market volatility triggering **defensive regime protection on 31.4% of trading days**, the asymmetric risk-reward profile preserved capital and generated positive absolute returns.

![2026 Out-of-Sample Performance](./assets/backtest_result_quarterly_trend_2026.png)

*The dual-panel visual illustrates 2026 unseen portfolio value progression against cash reserve requirements (top) alongside actual capped holdings vs. unconstrained opportunity capacity peaking at 25 stocks (bottom).*

---

## 🧠 Core Strategy & Risk Management Framework

### 1. Multi-Tier Trend & Volatility Screening
- **Multi-Timeframe Trend Alignment:** Combines long-term secular growth filters with medium-term momentum checkpoints to restrict entries strictly to confirmed uptrends.
- **Liquidity & Volatility Corridor:** Eliminates low-priced illiquid stocks and filters out both stagnant and hyper-volatile assets using normalized Average True Range (ATR) bounds.

### 2. Execution Logic & Realistic Order Emulation
- **Adaptive Mean-Reversion Entry:** Identifies empirically significant short-term pullbacks below moving-average baselines, dynamically adjusting entry thresholds based on prevailing market volatility regimes.
- **Gap-Aware Exits:** Stop-loss and take-profit evaluations prioritize overnight market opening gaps (`Open` price override) over simple intraday limit triggers, eliminating lookahead bias and unrealistic fills.
- **Post-Stop-Loss Cooldown:** Enforces a mandatory cooldown window before re-entering any stopped-out ticker to avoid premature re-entries during sustained sell-offs.

### 3. Dynamic Portfolio Allocation & Cash Buffer
- **Exposure Cap & Cash Reserve:** Capital is dynamically divided into fixed fractional slots with a strict concurrent position cap, enforcing a mandatory minimum unallocated cash buffer at all times.
- **Utilization-Based Sizing:** Dynamically adjusts position sizing tiers based on sustained portfolio utilization and market opportunity breadth to balance capital efficiency and risk exposure.

### 4. Adaptive Market Regime State Machine
- **Systemic Drawdown & Recovery Control:** Incorporates an object-oriented state machine that continuously monitors cross-sectional market breadth and drawdown severity. During systemic market stress, entry thresholds automatically widen to suppress premature entries, resetting only upon verified market rebound signals.

---

## 🏗️ Architecture & Modules

The codebase follows a modular design for maintainability, testing, and separation of concerns:

- `src/data_loader.py`: Parallel historical data fetching via `yfinance`, local disk pickle caching, and universe validation.
- `src/strategy.py`: Quantitative screening rules, ATR baseline computations, and daily gap-aware exit evaluators.
- `src/regime.py`: Object-oriented state machine managing dynamic market regime transitions and risk states.
- `src/reporter.py`: Comprehensive statistical reporting and dual-panel Matplotlib visualizations.
- `config.py`: Centralized configuration for hyperparameters, capital constraints, and universe definitions.
- `main.py`: Main execution runner orchestrating daily portfolio simulation, dynamic position sizing, and trade logging.

---

## 🛠️ Tech Stack & Requirements

- Python 3.10+
- Pandas, NumPy, Matplotlib, yfinance

---

*Disclaimer: This project is documented solely for technical portfolio and research demonstration purposes. Nothing in this repository constitutes financial, investment, or trading advice.*