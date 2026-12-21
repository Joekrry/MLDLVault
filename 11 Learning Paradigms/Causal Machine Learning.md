---
tags: [paradigms, causal-inference, uplift]
status: complete
---

# Causal Machine Learning

Use ML to estimate **causal effects** (what changes if we intervene), not only predictions. Foundations: [[Causal Inference Basics]].

## Quantities
Individual outcomes $Y(1),Y(0)$; **ATE** $=\mathbb E[Y(1)-Y(0)]$; **CATE** $\tau(x)=\mathbb E[Y(1)-Y(0)\mid X=x]$ (heterogeneous effect). Identification under unconfoundedness $(Y(0),Y(1))\perp T\mid X$ and overlap $0<e(x)<1$, $e(x)=P(T=1\mid x)$ (propensity).

## Meta-learners for CATE
| Learner | Idea |
|---|---|
| **S-learner** | One model $\mu(x,t)$; $\hat\tau=\hat\mu(x,1)-\hat\mu(x,0)$ (can shrink treatment effect to 0) |
| **T-learner** | Separate models per arm, subtract |
| **X-learner** (Künzel et al. 2019) | Impute individual effects with cross-arm models, then model them; weight by propensity; good with imbalanced arms |
| **R-learner** (Nie and Wager 2021) | Residualize outcome and treatment, $\min\sum\big[(Y-\hat m(X))-(T-\hat e(X))\tau(X)\big]^2$ |
| **DR-learner** | Doubly robust pseudo-outcomes regressed on $x$ |

## Double / debiased machine learning
(Chernozhukov et al. 2018.) Estimate nuisance functions $m(x)=\mathbb E[Y\mid x]$ and $e(x)$ with flexible ML using **cross-fitting** (sample splitting), then estimate the effect from residuals (Neyman-orthogonal score), giving $\sqrt n$-consistent, asymptotically normal estimates despite slow-converging nuisance models: valid confidence intervals ([[Confidence and Credible Intervals]]).

## Forests and uplift
**Causal forests** (Wager and Athey 2018): honest trees splitting to maximize treatment-effect heterogeneity, giving CATE estimates with confidence intervals ([[Random Forests]]). **Uplift modeling** in marketing: predict the incremental effect of a campaign on each customer (persuadables vs sure things vs lost causes); evaluate with Qini/uplift curves, which require randomized data.

## Pitfalls
Unconfoundedness is untestable; poor overlap yields extreme weights ([[Bias in Recommender Feedback]]); predictive accuracy is not causal accuracy; CATE evaluation is hard (no ground truth per individual): use randomized experiments, Qini curves, calibration of effect quantiles ([[Offline versus Online Evaluation]]); prediction models used for decisions create feedback loops; post-treatment variables as covariates bias estimates.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Huge variance of effect estimates | Poor overlap | Propensity histogram | Trimming, restrict population |
| Spurious heterogeneity | Overfitting noise | Cross-fitted validation | Honest estimation, regularize |
| Bias despite ML | Hidden confounders | Sensitivity analysis | Better design, instruments |

## Links
Related: [[Spurious Correlations and Shortcut Learning]], [[Trustworthy ML]].
