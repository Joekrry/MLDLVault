---
tags: [diagnostics, svm, kernels, failure-modes]
status: complete
---

# SVM and Kernel Failure Modes

| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Unscaled features** | Kernel (RBF, linear margin) depends on distances/norms; large-scale features dominate | Feature ranges; accuracy improves after scaling | Standardize ([[Support Vector Machines]]) |
| **Kernel width too small ($\gamma$ large)** | RBF becomes nearly diagonal Gram matrix: memorization, every point a support vector | Train ≈100%, validation poor; SV fraction near 100% | Tune $\gamma$ (median heuristic start) ([[Kernel Trick and Mercer Theorem]]) |
| **Kernel width too large** | Kernel ≈ constant/linear: underfit | Both errors high | Increase flexibility |
| **$C$ too large** | Hard-margin-like, fits noise, outlier-sensitive | Validation vs $C$ curve ([[Validation Curves]]) | Lower $C$ |
| **$C$ too small** | Over-regularized, wide margin | Underfit | Raise $C$ |
| **Wrong kernel** | Kernel mismatched with structure | CV across kernels | Domain-specific kernels, linear for high-dim sparse |
| **Scaling to large $n$** | $O(n^2)$–$O(n^3)$ time, $O(n^2)$ memory | Training time | Linear SVM, Nystrom/random features, subsampling ([[Kernel Ridge Regression]]) |
| **Non-PSD / invalid kernels** | Custom similarity not PSD | Negative Gram eigenvalues | Project to PSD, regularize |
| **Probabilities unavailable/poor** | Scores are margins | Calibration | Platt scaling ([[Calibration]]) |
| **Class imbalance** | Margin dominated by majority | Per-class recall | Class-weighted $C$ |
| **Multiclass handling** | One-vs-rest/one-vs-one inconsistency | Ties, per-class scores | [[Multiclass and Multilabel Strategies]] |
| **GP/KRR-specific: overconfident or bad length scale** | Marginal likelihood optimum degenerate | Uncertainty coverage | Priors on hyperparameters ([[Gaussian Processes]]) |
| **Numerical ill-conditioning** | Near-duplicate points, large $\gamma$ | Cholesky failures | Jitter, regularization ([[Condition Number and Numerical Linear Algebra]]) |

## Diagnostic workflow
Standardize; grid over $\log C$ and $\log\gamma$ (cross-validated, [[Cross-Validation]]); inspect support-vector fraction and margin violations; compare with linear baseline and logistic regression.

## Links
Related: [[Support Vector Regression]], [[Margin Theory]].
