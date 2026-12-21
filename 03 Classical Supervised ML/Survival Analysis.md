---
tags: [supervised, survival, censoring]
status: complete
---

# Survival Analysis

## Setting
Model time-to-event $T$ (failure, churn, death) with **censoring**: for some subjects only a lower bound is known (event not yet occurred). Right censoring: observe $\min(T,C)$ and indicator $\delta=\mathbb 1[T\le C]$. Ignoring censoring or dropping censored cases biases estimates ([[Estimators Bias and Consistency]]).

## Functions
Survival $S(t)=P(T>t)$; hazard $h(t)=\lim\frac{P(t\le T<t+dt\mid T\ge t)}{dt}=\frac{f(t)}{S(t)}$; cumulative hazard $H(t)=\int_0^th$, $S(t)=e^{-H(t)}$.

## Kaplan-Meier
Nonparametric estimate: $\hat S(t)=\prod_{t_i\le t}\big(1-\frac{d_i}{n_i}\big)$ with $d_i$ events and $n_i$ subjects at risk at time $t_i$. Compare groups by the log-rank test.

## Cox proportional hazards
$h(t\mid x)=h_0(t)\exp(\beta^\top x)$: baseline hazard unspecified, covariates act multiplicatively; $\beta$ estimated by maximizing the **partial likelihood** $\prod_{i:\delta_i=1}\frac{e^{\beta^\top x_i}}{\sum_{j\in R(t_i)}e^{\beta^\top x_j}}$ ($R$ = risk set), without $h_0$ (Cox 1972). $e^{\beta_k}$ is a hazard ratio. Assumes proportional hazards (check Schoenfeld residuals); extensions: time-varying covariates, stratification, regularized Cox (lasso), neural Cox models (DeepSurv), survival forests, discrete-time models ([[Lasso and Sparsity]], [[Generalized Linear Models]]).

## Evaluation
Concordance index (C-index: fraction of comparable pairs correctly ordered), time-dependent AUC, Brier score with censoring weights (IPCW), calibration of predicted survival ([[Calibration]]). Plain accuracy/RMSE on observed times is invalid with censoring.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Biased estimates | Informative censoring | Model censoring, sensitivity analysis |
| Poor fit at late times | Proportional-hazards violation | Stratify, time-varying effects |
| Immortal-time/leakage bias | Using future information in covariates | Careful time alignment ([[Leakage Detection]]) |

## Links
Related: [[Time Series Statistics]], [[Causal Inference Basics]].
