---
tags: [supervised, svm, regression]
status: complete
---

# Support Vector Regression

## Loss
The $\varepsilon$-insensitive loss ignores errors within a tube: $\ell_\varepsilon(r)=\max(0,\lvert r\rvert-\varepsilon)$. Primal: $\min\tfrac12\lVert w\rVert^2+C\sum(\xi_i+\xi_i^*)$ s.t. $y_i-f(x_i)\le\varepsilon+\xi_i$, $f(x_i)-y_i\le\varepsilon+\xi_i^*$, $\xi,\xi^*\ge0$.

## Dual and sparsity
Dual variables $\alpha_i,\alpha_i^*\in[0,C]$; $f(x)=\sum(\alpha_i-\alpha_i^*)k(x_i,x)+b$. Points strictly inside the tube have zero coefficients, so the solution is sparse in the data (support vectors are points on or outside the tube) ([[Support Vector Machines]], [[Kernel Trick and Mercer Theorem]]).

## Hyperparameters
$\varepsilon$ (tube width: larger gives sparser, smoother, less accurate fits; set relative to noise scale), $C$ (penalty on outliers; large $C$ approaches fitting all points), kernel parameters. $\nu$-SVR parameterizes the fraction of support vectors instead of $\varepsilon$.

## Properties
The loss is linear for large errors, hence robust like Huber/MAE ([[Regression Loss Functions]]), unlike kernel ridge's squared loss ([[Kernel Ridge Regression]]). No probabilistic output.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Flat prediction | $\varepsilon$ too large | Fraction of SVs | Reduce $\varepsilon$ |
| Overfit | $C$, $\gamma$ large | CV | Tune |
| Slow | $O(n^2$–$n^3)$ | Time | Subsample, linear SVR |
| Target scale mismatch | $\varepsilon$ not scale-aware | Standardize $y$ | Standardize targets |

## Links
Related: [[Quantile and Robust Regression]].
