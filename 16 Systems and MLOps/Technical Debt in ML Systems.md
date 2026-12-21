---
tags: [mlops, engineering, debt]
status: complete
---

# Technical Debt in ML Systems

Sculley et al. (2015), "Hidden Technical Debt in Machine Learning Systems": ML systems accrue the usual software debt **plus** ML-specific debt, because model code is a small fraction of the system and behavior depends on data.

## ML-specific forms
| Debt | Description |
|---|---|
| **Entanglement (CACE)** | "Changing Anything Changes Everything": features, hyperparameters and data are coupled; improving one input shifts others |
| **Hidden feedback loops** | Model outputs influence future training data (recommenders, fraud, credit) so models change their own environment ([[Bias in Recommender Feedback]], [[Production Degradation]]) |
| **Undeclared consumers** | Other systems silently depend on model outputs; changes break them |
| **Data dependencies** | Unstable data sources, underutilized or legacy features (bundled, epsilon, correlated features), costly to maintain ([[Feature Selection]], [[Dataset Documentation and Versioning]]) |
| **Pipeline jungles and glue code** | Ad hoc data-prep scripts and format conversions around general-purpose packages |
| **Dead experimental code paths** | Accumulated flags and experiments |
| **Configuration debt** | Many untested hyperparameters/config options ([[Experiment Tracking and Reproducibility]]) |
| **Changes in the external world** | Thresholds fixed from past data; drift ([[Monitoring and Drift Detection]]) |
| **Abstraction and reproducibility debt**, **prototype-to-production gaps** | |

## Mitigation
Isolate models with well-defined interfaces and contracts; version data, features and models; remove unused features and code paths (ablate feature value; [[Ablation Studies]]); regular dependency audits; end-to-end tests and an **ML test score** rubric (tests for data, model, infrastructure, monitoring: Breck et al. 2017); design for monitoring and rollback ([[Model Deployment Patterns]]); manage feedback loops with exploration and holdouts; document ownership; budget time for refactoring; prefer simple models when adequate ([[Baselines and Human-Level Performance]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Fixing one thing breaks others | Entanglement | Isolation, regression tests |
| Unknown downstream breakage | Undeclared consumers | Access control, consumer registry |
| Pipeline fragile, no one understands | Pipeline jungle | Consolidate, document |

## Links
Related: [[ML Pipelines and Feature Stores]], [[Training-Serving Skew]].
