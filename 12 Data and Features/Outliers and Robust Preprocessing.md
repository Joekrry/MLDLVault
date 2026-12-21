---
tags: [data, outliers, robustness]
status: complete
---

# Outliers and Robust Preprocessing

## What is an outlier
An observation far from the bulk of the data: genuine rare events, measurement/entry errors, or members of another population. Whether to remove, transform or keep depends on cause and goal (outliers can be the signal, as in fraud detection; [[Isolation Forest]], [[Local Outlier Factor]]).

## Detection
Univariate: z-score (assumes near-normal; masked by the outliers themselves), **robust z-score** with median and MAD ($0.6745(x-\text{med})/\text{MAD}$), IQR fences ($Q_1-1.5\,\text{IQR}$, $Q_3+1.5\,\text{IQR}$). Multivariate: Mahalanobis distance (with robust covariance such as MCD; [[Multivariate Gaussian]]), isolation forest, LOF, DBSCAN noise points, residuals and leverage/Cook's distance in regression ([[Regression Diagnostics]]), autoencoder reconstruction error. Domain rules (physically impossible values, unit errors, sentinel codes like -999).

## Treatment
| Option | Notes |
|---|---|
| Fix errors | Correct units/entries; handle sentinel values as missing ([[Missing Data]]) |
| Remove | Only with justification; document; can bias estimates and remove important cases |
| **Winsorize / clip** | Cap at percentiles (e.g. 1st/99th), computed on training data |
| Transform | Log, Box-Cox, rank/quantile transform ([[Feature Scaling and Normalization]]) |
| Robust scaling and estimators | Median/IQR scaling; trimmed means; Huber/quantile regression ([[Quantile and Robust Regression]]) |
| Robust losses | MAE, Huber, Tukey bisquare; bounded losses for label outliers ([[Regression Loss Functions]], [[Label Noise Diagnosis]]) |
| Tree models | Insensitive to feature outliers |
| Separate model/indicator | Flag extremes, model separately |

## Rules
Compute thresholds on training data only ([[Data Leakage]]); apply the same rule at serving; prefer handling consistent with deployment (extremes will occur live); examine outliers before deciding; outliers in the target distort squared-error fits and evaluation metrics ([[Regression Metrics]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Fit dominated by few points | Outliers under MSE | Robust loss, clipping |
| Model fails on legitimate extremes | Over-aggressive removal | Keep extremes, cap rather than drop |
| Masking of outliers | Non-robust statistics | Robust estimates |

## Links
Related: [[Feature Engineering]], [[Anomaly Detection in Time Series]].
