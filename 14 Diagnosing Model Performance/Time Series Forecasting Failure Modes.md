---
tags: [diagnostics, time-series, failure-modes]
status: complete
---

# Time Series Forecasting Failure Modes

| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Lookahead/leakage** | Features or normalization use future data; random splits; rolling windows include current target | Perfect backtest, collapse live; inspect feature timestamps ([[Leakage Detection]]) | Strict point-in-time features, time-ordered splits, rolling-origin evaluation ([[Time Series Forecasting with ML]]) |
| **Nonstationarity** | Trend, level shifts, variance changes, regime changes | Rolling error, stationarity tests ([[Time Series Statistics]]) | Differencing, detrending, adaptive retraining, instance normalization |
| **Persistence illusion** | Model mostly copies last value; high $R^2$ from trend | Compare with naive/seasonal-naive; MASE ([[Regression Metrics]]) | Evaluate skill vs baselines |
| **Recursive error accumulation** | Multi-step predictions fed back | Error vs horizon | Direct multi-horizon, sequence models |
| **Seasonality/holiday mishandling** | Missing calendar effects, moving holidays | Residual autocorrelation at seasonal lags | Calendar features, Fourier terms |
| **Overfitting with many lags/features** | High dimension vs short history | Walk-forward validation | Regularization, global models |
| **Outliers and structural breaks** | One-off events (promotions, outages, COVID) | Residual spikes | Intervention variables, robust loss, excluding events |
| **Intermittent/sparse demand** | Many zeros | Zero fraction, MAPE blow-ups | Croston/TSB, count models |
| **Wrong metric** | MAPE with zeros, RMSE dominated by large series | Metric by series | MASE, scaled metrics, probabilistic scores |
| **Covariate availability mismatch** | Known-future covariates not truly known at forecast time | Audit covariates | Forecasted covariates with uncertainty |
| **Hierarchy incoherence** | Series forecasts don't sum | Aggregation check | Reconciliation |
| **Poor uncertainty** | Intervals too narrow | Coverage test | Quantile/conformal methods ([[Probabilistic Scoring Rules]]) |
| **Benchmark artifacts** | Small, seasonal long-horizon datasets favor simple models | Baseline (DLinear/naive) comparison ([[Deep Time Series Models]]) | Strong baselines |

## Diagnostic workflow
Plot forecasts vs actuals by horizon and over time; rolling-origin backtests with several origins; residual ACF; compare to naive, seasonal-naive and ETS; verify all features' availability timestamps; stress-test on regime changes.

## Links
Related: [[Anomaly Detection in Time Series]], [[Production Degradation]].
