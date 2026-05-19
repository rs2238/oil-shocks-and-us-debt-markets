# Oil Shocks & U.S. Debt Markets: A Time Series Analysis

A Box-Jenkins ARIMAX analysis quantifying the relationship between Brent crude oil prices and U.S. 10-Year Treasury yields from January 2000 through December 2024.

## Overview

Two competing channels link oil revenues to Treasury yields:

- **Petrodollar recycling**: Dollar surpluses from oil exports flow back into Treasury markets, increasing demand and *suppressing* yields.
- **Inflation signal**: Rising oil prices signal future inflation, prompting investors to demand higher yields.

This project uses a Box-Jenkins ARIMAX framework to determine which channel dominated over the past 25 years. The evidence clearly favors the inflation signal channel — a 1% increase in Brent crude prices is associated with a 0.311% increase in Treasury yields in the same month (t = 7.25, p < 0.001), with no meaningful effect at longer lags.

## Data

| Series | Source | Frequency | Coverage |
|---|---|---|---|
| 10-Year Treasury Constant Maturity Rate (`DGS10`) | FRED | Monthly avg. | Jan 2000 – Dec 2024 |
| Brent Crude Oil Spot Price (`DCOILBRENTEU`) | FRED | Monthly avg. | Jan 2000 – Dec 2024 |

Data is pulled directly from FRED via the `quantmod` package. Daily values are aggregated to monthly averages before analysis.

## Methodology

1. **Stationarity** — ADF tests confirm both log series are I(1); first differencing achieves stationarity.
2. **ARIMA selection** — Six candidate models fit to Δ log yield; AIC and BIC both select ARIMA(0,1,1). Ljung-Box test (20 lags, p = 0.924) confirms white noise residuals.
3. **ARIMAX specification** — Δ log Brent added as an exogenous variable at lags 0–3. Lag 0 outperforms all alternatives (ΔAIC = −50.47 vs. baseline); lags 2–3 perform worse than the baseline, ruling out delayed petrodollar transmission.
4. **Forecast evaluation** — Models retrained on 2000–2022, evaluated on 2023–2024 (24 observations). ARIMAX achieves the lowest RMSE (0.053) and MAE (0.044), reducing forecast error by ~7% and ~10% respectively vs. a random walk.

## Results

| Model | AIC | BIC |
|---|---|---|
| ARIMA(0,1,1) Baseline | −666.69 | −655.59 |
| **ARIMAX (lag 0)** | **−717.16** | **−702.36** |
| ARIMAX (lag 1) | −671.31 | −656.52 |
| ARIMAX (lag 2) | −663.06 | −648.28 |

| Model | RMSE | MAE |
|---|---|---|
| Random Walk | 0.0570 | 0.0483 |
| ARIMA(0,1,1) | 0.0569 | 0.0475 |
| Holt-Winters | 0.0561 | 0.0473 |
| **ARIMAX (lag 0)** | **0.0532** | **0.0435** |

**Final model parameter estimates (ARIMAX(0,1,1)):**

| Parameter | Estimate | Std. Error | t | p |
|---|---|---|---|---|
| MA(1) | 0.265 | 0.058 | 4.59 | < 0.001 |
| Intercept | −0.003 | 0.005 | −0.48 | 0.633 |
| Brent (β) | 0.311 | 0.043 | 7.25 | < 0.001 |

## Repository Structure

```
├── code.R                              # Full analysis script
└── oil_shocks_and_us_debt_markets.pdf  # Write-up with figures and discussion
```

## Requirements

```r
install.packages(c("quantmod", "zoo", "dplyr", "forecast", "tseries", "lubridate"))
```

The script pulls data directly from FRED at runtime — no manual data download required.

## Usage

Run `code.R` end-to-end. The script will:

1. Fetch and preprocess both series from FRED
2. Produce all figures (raw series, ACF/PACF, residual diagnostics, forecast comparison)
3. Print AIC/BIC comparison tables for ARIMA and ARIMAX candidates
4. Print ARIMAX parameter estimates and Ljung-Box test results
5. Print RMSE/MAE for all forecast models on the 2023–2024 test period
6. Generate a 12-month forward forecast under a stable oil price assumption

> **Note:** The post-sample evaluation uses realized Brent prices over the test period, which would not be available in a live forecasting setting. The forward forecast assumes oil prices remain near their recent 24-month average.

## Limitations

- Brent crude is used as a proxy for Middle Eastern petrodollar revenues; it does not capture sovereign wealth fund flows directly.
- The ARIMAX forward forecast requires an oil price assumption, limiting its practical use without an independent oil price forecast.
- The sample excludes the 1970s–1990s petrodollar system, which had structurally different dynamics.
