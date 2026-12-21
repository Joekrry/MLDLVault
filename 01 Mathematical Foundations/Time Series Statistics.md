---
tags: [statistics, time-series]
status: complete
---

# Time Series Statistics

## Stationarity and autocorrelation
A series is (weakly) stationary if mean and autocovariance $\gamma(k)=\operatorname{Cov}(X_t,X_{t+k})$ are time-invariant. Autocorrelation function $\rho(k)=\gamma(k)/\gamma(0)$; partial autocorrelation (PACF) removes intermediate lags. Most methods assume stationarity; trends and seasonality are removed by differencing or decomposition. Tests: ADF (null: unit root), KPSS (null: stationary).

## ARIMA family
- **AR($p$):** $X_t=\sum_{i=1}^p\phi_iX_{t-i}+\varepsilon_t$; stationary iff roots of $1-\sum\phi_iz^i$ lie outside the unit circle. PACF cuts off at lag $p$.
- **MA($q$):** $X_t=\varepsilon_t+\sum\theta_j\varepsilon_{t-j}$; ACF cuts off at lag $q$.
- **ARIMA($p,d,q$):** ARMA after $d$ differences; SARIMA adds seasonal terms. Select by AIC/BIC and residual checks (residuals should be white noise: Ljung-Box test).

## Evaluation
Forecast with time-ordered splits (rolling/expanding origin), not random folds ([[Cross-Validation]]); compare to naive and seasonal-naive baselines; MASE ([[Regression Metrics]]).

## Pitfalls
Spurious regression between two trending series; leakage from future information or centering using the whole series ([[Leakage Detection]]); nonstationary relationships break models ([[Time Series Forecasting Failure Modes]]); effective sample size is reduced by autocorrelation ([[Law of Large Numbers and CLT]]).

## Links
Related: [[Stochastic Processes]], [[Regression Diagnostics]].
