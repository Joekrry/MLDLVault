---
tags: [mlops, monitoring, drift]
status: complete
---

# Monitoring and Drift Detection

Production degradation causes and responses are in [[Production Degradation]]; detection statistics in [[Distribution Shift Detection]]. This note covers the monitoring system.

## Layers of monitoring
| Layer | Signals |
|---|---|
| **System** | Latency percentiles, error rates, throughput, resource utilization, queue depth ([[Inference Serving]]) |
| **Data quality** | Schema violations, missing/null rates, out-of-range values, new categories, volume, freshness |
| **Input drift** | Per-feature PSI/KS/$\chi^2$, embedding-distance drift, multivariate domain-classifier AUC |
| **Prediction/output drift** | Score distribution, predicted class rates, confidence/uncertainty ([[Calibration Failures]], [[Uncertainty Quantification]]) |
| **Performance** | Accuracy/AUC/business KPIs when labels arrive (often delayed); label-free proxies; periodic sampled human labeling |
| **Fairness/slices** | Metrics by subgroup ([[Subgroup Performance Gaps]]) |
| **LLM/generative** | Refusal and toxicity rates, hallucination checks, user feedback, cost per request ([[LLM Evaluation]]) |

## Design
Establish **reference windows** (training or recent stable data) and compare rolling windows; choose thresholds tied to performance impact, not only statistical significance (large $n$ makes trivial shifts significant; [[Multiple Testing Corrections]]); control alert fatigue (aggregate alerts, severity levels, seasonality-aware baselines); dashboards with drill-down; log inputs and predictions (privacy-aware) with request IDs to join delayed labels; ground-truth feedback loops and labeling pipelines; ownership and runbooks (what to do when alerts fire: retrain, rollback, investigate upstream data; [[Model Deployment Patterns]]).

## Estimating performance without labels
Confidence-based estimators (average confidence, if calibrated), importance-weighted validation under covariate shift, domain-classifier-based performance estimation, agreement between model and shadow model; all require assumptions ([[Dataset Shift Taxonomy]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Alerts ignored | Too noisy | Alert precision | Impact-based thresholds |
| Silent degradation | No label feedback | Delay of ground truth | Sampling, proxy metrics |
| False drift alarms | Seasonality | Compare to same period | Seasonal reference |

## Links
Related: [[Training-Serving Skew]], [[Technical Debt in ML Systems]].
