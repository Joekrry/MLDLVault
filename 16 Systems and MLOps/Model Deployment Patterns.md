---
tags: [mlops, deployment, release]
status: complete
---

# Model Deployment Patterns

## Release strategies
| Pattern | Description | Use |
|---|---|---|
| **Shadow (dark launch)** | New model receives live traffic and logs predictions, but its output is not used | Validate behavior, latency, and offline-online agreement without risk |
| **Canary** | Route a small percentage (1–5%) of traffic to the new model; monitor; ramp up gradually | Limit blast radius |
| **A/B test** | Randomized split with a pre-registered metric and sample size ([[Offline versus Online Evaluation]], [[Statistical Power and Sample Size]]) | Measure causal impact on business metrics |
| **Blue-green** | Two full environments; switch traffic atomically; instant rollback | Zero-downtime releases |
| **Interleaving, multi-armed bandit rollout** | Adaptive allocation to better variant ([[Multi-armed and Contextual Bandits]]) | Faster learning, ranking systems |
| **Champion-challenger** | Continuous comparison of production (champion) vs candidate | Ongoing improvement |
| **Rolling update** | Replace instances gradually | Infrastructure-level |

## Delivery forms
Online service/API, batch scoring, streaming inference, edge/on-device (quantized models; [[Model Compression]]), embedded in applications; containers and orchestration (Kubernetes), serverless, model registries with staged promotion (staging → production) ([[Inference Serving]]).

## Safeguards
**Rollback** plan and automated triggers (error rate, latency, metric thresholds, drift alarms), feature flags, kill switches, fallbacks to a previous model or rules, guardrail metrics, approval gates, versioned artifacts and reproducible builds ([[Experiment Tracking and Reproducibility]]), canary on both model and data pipeline changes, post-deployment monitoring ([[Monitoring and Drift Detection]]).

## Pitfalls
Evaluating a canary on too little traffic (underpowered); novelty/seasonality effects in A/B tests; feedback loops contaminating evaluation ([[Bias in Recommender Feedback]]); interference between treatment and control; changing multiple things at once; ignoring slice-level regressions ([[Subgroup Performance Gaps]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Canary looks fine, full rollout fails | Underpowered/non-representative canary | Longer, stratified canary |
| Slow rollback | No versioned artifact | Registry, blue-green |
| Metric gains vanish later | Novelty effect | Longer holdouts |

## Links
Related: [[Training-Serving Skew]], [[ML Pipelines and Feature Stores]].
