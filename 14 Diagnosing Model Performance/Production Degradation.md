---
tags: [diagnostics, mlops, drift, monitoring]
status: complete
---

# Production Degradation

Models that perform well offline degrade after deployment for data, system or feedback reasons.

## Causes
| Cause | Description |
|---|---|
| **Data drift** | Input distribution changes (covariate shift, new populations, seasonality, upstream changes) ([[Distribution Shift Detection]]) |
| **Concept drift** | Relationship $p(y\mid x)$ changes (user behavior, adversaries, policies) |
| **Label/prior shift** | Class balance changes |
| **Training-serving skew** | Different code paths, preprocessing, feature definitions, or missing/default values between training and serving; feature computed with different latency/time-travel ([[Train-Test Mismatch]]) |
| **Upstream data/schema changes** | Renamed columns, unit changes, new categories, null spikes, broken sensors, vendor changes |
| **Feedback loops** | Model outputs influence future data (recommendations, fraud, credit); self-fulfilling predictions; selection bias ([[Bias in Recommender Feedback]]) |
| **Adversarial adaptation** | Fraudsters, spammers adapt to the model |
| **Dependency/library changes** | Version upgrades altering numerics or tokenizers |
| **Degenerate monitoring** | Metrics with delayed or missing labels |

## Monitoring
- **Data quality:** schema, null rate, ranges, categorical value sets, volume.
- **Input drift:** PSI/KS/embedding distances per feature ([[Distribution Shift Detection]]).
- **Prediction drift:** score distribution, positive rate, confidence ([[Calibration Failures]]).
- **Performance:** when labels arrive (delayed); proxy metrics; shadow/champion-challenger comparisons; holdout and randomized control slices.
- **System:** latency, errors, throughput, resource use ([[KV Cache and Inference Optimization]] for LLMs).
- **Slice-level** metrics ([[Subgroup Performance Gaps]]); alert on both statistical significance and practical impact.

## Response
Rollback to previous model; retrain on recent data (scheduled or triggered); online/continual learning with safeguards; feature fixes; threshold recalibration; human-in-the-loop fallback; periodic relabeling and audits; canary and A/B rollouts ([[Offline versus Online Evaluation]]); log inputs and predictions for debugging and future training (privacy permitting).

## Prevention
Single source of truth for feature definitions (feature stores), point-in-time correctness, integration tests comparing offline and online features, data contracts, versioned data/models/code, reproducible pipelines ([[Reproducibility and Seed Variance]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Sudden drop after release | Skew or pipeline bug | Compare offline/online features |
| Gradual decay | Drift | Retrain cadence, monitoring |
| Metrics improve but outcomes worsen | Feedback loop/proxy | Controlled experiments |

## Links
Related: [[Time Series Forecasting Failure Modes]], [[Leakage Detection]].
