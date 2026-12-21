---
tags: [time-series, anomaly-detection]
status: complete
---

# Anomaly Detection in Time Series

## Types
Point anomalies (spikes), contextual anomalies (normal globally but not for the season/context), collective anomalies (an unusual subsequence), change points/regime shifts.

## Approaches
- **Forecasting residuals:** fit a forecaster (ARIMA, LSTM, boosted trees) and flag points where $\lvert y_t-\hat y_t\rvert$ exceeds a threshold, e.g. $k$ robust standard deviations or a quantile of past residuals ([[Time Series Forecasting with ML]], [[Deep Time Series Models]]).
- **Reconstruction:** autoencoders on normal windows; high reconstruction error flags anomalies ([[Autoencoders]]); may reconstruct anomalies too well.
- **Statistical:** seasonal decomposition (STL) + robust z-scores, ESD, CUSUM, Bayesian change-point detection, EWMA control charts.
- **Window-based detectors:** isolation forest or LOF on window features, matrix profile (nearest-neighbor distance of subsequences; discord discovery), one-class models ([[Isolation Forest]], [[Local Outlier Factor]], [[One-Class SVM]]).
- Multivariate: Mahalanobis distance, graph/attention models of inter-sensor relations.

## Thresholding and evaluation
Choose thresholds from validation data and costs ([[Confusion Matrix and Thresholding]]); dynamic thresholds adapt to drift (EVT-based). Anomalies are rare, so use precision-recall ([[Precision-Recall Curves and Average Precision]]). **Point-adjust** scoring (an entire anomalous segment counts as detected if any point is flagged) inflates $F_1$ and made weak methods look strong (Kim et al. 2022); label boundaries are ambiguous; prefer time-tolerant range-based metrics.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Alarm storms | Non-stationarity/seasonality | False positives by time of day | Seasonal baselines, adaptive thresholds |
| Misses slow drifts | Residual threshold insensitive | Cumulative statistics | CUSUM/change-point methods |
| Inflated benchmark scores | Point-adjust protocol | Recompute without it | Stricter metrics |
| Training data contains anomalies | Contamination | Data audit | Robust training, filtering |

## Links
Related: [[Time Series Statistics]], [[Production Degradation]].
