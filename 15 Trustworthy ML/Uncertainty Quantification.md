---
tags: [trustworthy-ml, uncertainty]
status: complete
---

# Uncertainty Quantification

## Types
- **Aleatoric** (data) uncertainty: irreducible noise in the outcome given inputs (e.g. label ambiguity, measurement noise); heteroscedastic regression models the noise variance as a function of $x$ ([[Regression Loss Functions]]).
- **Epistemic** (model) uncertainty: uncertainty about the model/parameters due to limited data; reducible with more data; high far from training data.
For a Bayesian predictive: $\operatorname{Var}[y]=\mathbb E_\theta[\sigma^2(x,\theta)]+\operatorname{Var}_\theta[\mu(x,\theta)]$ (aleatoric + epistemic, law of total variance; [[Expectation Variance and Covariance]]). For classification, entropy of the mean prediction = total, expected entropy = aleatoric, difference = mutual information (BALD) = epistemic ([[Mutual Information]]).

## Methods
| Method | Description |
|---|---|
| **Deep ensembles** (Lakshminarayanan et al. 2017) | Train $M$ networks from different initializations; predictive spread; strong, simple baseline for uncertainty and OOD ([[Ensemble Diversity Theory]]) |
| **MC dropout** | Dropout at test time ([[Dropout and Variants]]) |
| **Bayesian neural networks** (VI, Laplace, SWAG, SGLD) | ([[Bayesian Neural Networks]]) |
| **Gaussian processes** | Principled uncertainty for small data ([[Gaussian Processes]]) |
| **Heteroscedastic/evidential heads** | Predict variance or Dirichlet evidence (evidential deep learning; criticized for not capturing epistemic uncertainty reliably) |
| **Quantile regression, conformal prediction** | Distribution-free intervals ([[Conformal Prediction]], [[Quantile and Robust Regression]]) |
| **Post-hoc calibration** | Temperature scaling ([[Calibration]]) |
| **Distance-aware models** (SNGP, DUE) | Spectral normalization + GP output layer ([[Weight and Spectral Normalization]]) |

## Evaluation
Proper scoring rules (NLL, Brier, CRPS; [[Probabilistic Scoring Rules]]), calibration/coverage of intervals, selective prediction (risk-coverage curves, AURC), OOD detection AUROC ([[Out-of-Distribution Detection]]), active-learning gains ([[Active Learning]]). Uncertainty estimates are only useful if they correlate with errors on the relevant shifts.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Overconfident under shift | Misspecified/approximate posterior | Coverage on shifted data ([[Calibration Failures]]) | Ensembles, recalibration |
| Ensemble members too similar | Low diversity | Disagreement | Different architectures/data |
| Confusing aleatoric with epistemic | Method conflates | Synthetic tests | Proper decomposition |

## Links
Related: [[Overconfidence and OOD Behavior]], [[Trustworthy ML]].
