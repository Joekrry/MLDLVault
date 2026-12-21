---
tags: [time-series, forecasting]
status: complete
---

# Time Series Forecasting with ML

## Framing
Predict $y_{t+1:t+h}$ from past values and covariates. Convert to supervised learning by **windowing**: features are lags $y_{t-1..t-L}$, rolling statistics, calendar features (hour, weekday, holiday), known future covariates (price, promotions) and static attributes (store, category). Targets: direct (one model per horizon), recursive (one-step model fed its own predictions, accumulating error) or multi-output.

## Baselines first
Naive (last value), seasonal naive ($y_{t-m}$), moving average, ETS/ARIMA ([[Time Series Statistics]]). Many deep models fail to beat strong baselines; gradient-boosted trees with lag features are strong (M5 competition winners used LightGBM; [[XGBoost LightGBM CatBoost]]).

## Backtesting
**Rolling-origin** evaluation: train up to $t$, forecast horizon $h$, advance the origin, repeat; never shuffle ([[Cross-Validation]]). Include a gap if features look back. Report error by horizon and series.

## Leakage traps
Future covariates unavailable at prediction time, normalizing with full-series statistics, target encoding over time, random splits, rolling features whose window includes $t$, holiday features computed from future knowledge ([[Leakage Detection]], [[Time Series Forecasting Failure Modes]]).

## Metrics
MAE, RMSE, MAPE/sMAPE (problems near zero), **MASE** (scaled by naive in-sample error), pinball loss/CRPS and interval coverage for probabilistic forecasts ([[Regression Metrics]], [[Probabilistic Scoring Rules]]). Hierarchical reconciliation when forecasts must sum across levels.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Great backtest, poor live | Leakage, shift | Pipeline audit | Strict time alignment |
| Forecast lags (copies last value) | Learned persistence | Compare to naive | Better features, detrending |
| Fails at regime changes | Non-stationarity | Rolling error | Retrain, adaptive models |
| Intermittent demand errors | Many zeros | Zero fraction | Croston-style, count models |

## Links
Related: [[Deep Time Series Models]], [[Anomaly Detection in Time Series]].
