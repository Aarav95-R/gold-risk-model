# Gold Price Risk Model

**Status: in progress.** The data layer is built and tested. The simulation, risk and plotting modules described under *Planned design* are not implemented yet.

A Monte Carlo framework for gold price risk: Geometric Brownian Motion (GBM) with regime-switching volatility, producing Value at Risk (VaR) and Conditional VaR (Expected Shortfall) over 30, 60 and 90 trading-day horizons, then **backtesting those VaR forecasts against what actually happened**.

## What works today

| Component | File | State |
|---|---|---|
| Gold futures data (`GC=F`) and GBM calibration (annualised drift and volatility from log-returns) | `gold_risk/data.py` | ✅ Done |
| Unit tests with a mocked data feed (no network needed) | `tests/test_data.py` | ✅ Done |
| Regime detection, simulation, VaR/CVaR, plots, entry point | see below | ⏳ Planned |

```bash
pip install -r requirements.txt
python -m pytest -q
```

## Planned design

```
gold-risk-model/
├── main.py                  # Entry point: fetch → detect regime → simulate → risk → report
├── gold_risk/
│   ├── data.py              # ✅ Fetch GC=F, compute log-returns, calibrate mu and sigma
│   ├── config.py            # Model parameters and constants
│   ├── regime.py            # Rolling-volatility regime detection
│   ├── simulation.py        # Vectorised GBM price-path simulation
│   ├── risk.py              # VaR and CVaR
│   ├── backtest.py          # VaR backtesting (Kupiec and Christoffersen tests)
│   └── plotting.py          # Path fans and return distributions
└── tests/
```

### Geometric Brownian Motion

Each simulated price path follows

```
S(t + dt) = S(t) * exp((mu - 0.5 * sigma^2) * dt + sigma * sqrt(dt) * Z),   Z ~ N(0, 1),  dt = 1/252
```

with `mu` and `sigma` calibrated from real `GC=F` closes by `data.py`.

### Regime switching

21-day rolling annualised volatility is compared with its long-run level to choose a low-volatility or high-volatility parameter set, so the simulation reflects current market conditions.

### Risk metrics

| Metric | Definition |
|--------|------------|
| VaR 95% | Loss not exceeded in 95% of simulated scenarios |
| CVaR 95% | Average loss in the worst 5% of simulated scenarios |

### VaR backtesting

A VaR model is only useful if it is right about how often it is wrong. The backtest walks forward through history, forecasts each day's 95% VaR using only past data, and counts the days the actual loss exceeded it:

- **Kupiec test**: is the exceedance rate consistent with 5%?
- **Christoffersen test**: are exceedances independent, or do they cluster in volatile periods?

### Parameters (planned `config.py`)

| Parameter | Default | Description |
|-----------|---------|-------------|
| `N_SIMS` | 10,000 | Monte Carlo paths |
| `HORIZONS` | 30, 60, 90 | Forecast horizons in trading days |
| `VAR_CONFIDENCE` | 0.95 | VaR confidence level |
| `ROLLING_WINDOW` | 21 | Days used for regime detection |
| `RANDOM_SEED` | 42 | Seed for reproducibility |
