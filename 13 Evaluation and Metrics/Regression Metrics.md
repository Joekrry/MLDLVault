---
tags: [evaluation, regression, metrics]
status: complete
---

# Regression Metrics

For targets $y_i$, predictions $\hat y_i$, residuals $r_i=y_i-\hat y_i$, $n$ examples.

## Definitions
| Metric | Formula | Target of optimum |
|---|---|---|
| MSE | $\frac1n\sum r_i^2$ | Conditional mean |
| RMSE | $\sqrt{\text{MSE}}$ | Conditional mean; same units as $y$ |
| MAE | $\frac1n\sum\lvert r_i\rvert$ | Conditional median |
| $R^2$ | $1-\frac{\sum r_i^2}{\sum(y_i-\bar y)^2}$ | Fraction of variance explained relative to predicting $\bar y$ |
| MAPE | $\frac1n\sum\lvert r_i/y_i\rvert$ | Biased toward under-prediction; undefined at $y_i=0$ |
| SMAPE | $\frac1n\sum\frac{2\lvert r_i\rvert}{\lvert y_i\rvert+\lvert\hat y_i\rvert}$ | Symmetric-looking but still asymmetric; unstable near 0 |
| Pinball (quantile) loss | $\frac1n\sum\max\big(\tau r_i,(\tau-1)r_i\big)$ | $\tau$-quantile |

The optimum column follows from minimizing the expected loss pointwise: squared loss gives $\mathbb E[y\mid x]$, absolute loss gives the median, pinball loss gives the $\tau$-quantile.

## Properties
- RMSE penalizes large errors more than MAE; with outliers, they can rank models differently.
- $R^2$ computed on test data can be negative (worse than predicting the test mean). It depends on the variance of $y$, so it is not comparable across datasets. Use training mean as the reference when comparing to a deployable baseline ([[Baselines and Human-Level Performance]]).
- Percentage errors require strictly positive targets; scale-free alternatives include MASE (Hyndman and Koehler 2006), which scales by the naive-forecast MAE.
- Metrics on log-transformed targets weigh relative errors; back-transformed predictions are biased estimates of the mean.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| RMSE much larger than MAE | Heavy-tailed errors | Residual histogram | Inspect outliers ([[Error Analysis and Slice Discovery]]) |
| MAPE explodes | Targets near 0 | Min of $\lvert y\rvert$ | Use MASE or MAE |
| High $R^2$, bad forecasts | Trend or autocorrelation inflates it | Compare to naive forecast | Evaluate with time-aware split ([[Cross-Validation]]) |

## References
- Hyndman and Koehler (2006). Another look at measures of forecast accuracy. International Journal of Forecasting.

## Links
Related: [[Probabilistic Scoring Rules]], [[Metric Selection and Business Alignment]].
