---
tags: [supervised, linear-models, sparsity]
status: complete
---

# Lasso and Sparsity

## Definition
$\hat w=\arg\min\frac1{2n}\lVert y-Xw\rVert^2+\lambda\lVert w\rVert_1$ (Tibshirani 1996). Equivalent to MAP with a Laplace prior ([[Regularization as MAP Estimation]]). Convex but not strictly (unique if columns in general position). The $\ell_1$ ball has corners on axes, so the optimum often lies at a corner, giving exact zeros ([[Norms and Inner Products]]).

## Soft-thresholding
For orthonormal design ($X^\top X=nI$): $\hat w_j=\operatorname{sign}(z_j)(\lvert z_j\rvert-\lambda)_+$ with $z_j$ the OLS coefficient: shrink by $\lambda$ and truncate small ones to zero. In general solved by coordinate descent with this update on partial residuals ([[Coordinate Descent]]) or proximal gradient ([[Proximal Methods and ISTA]]). KKT condition: $\frac1nx_j^\top(y-Xw)=\lambda\operatorname{sign}(w_j)$ if $w_j\ne0$, $\lvert\cdot\rvert\le\lambda$ if $w_j=0$ ([[Constrained Optimization and Duality]]). The regularization path is piecewise linear in $\lambda$, computed exactly by LARS (Efron et al. 2004).

## Selection and bias
Lasso performs variable selection and shrinkage. **Selection consistency** requires the irrepresentable condition (features outside the true support are not too correlated with those inside) plus a beta-min condition (Zhao and Yu 2006; Wainwright 2009); $\lambda\sim\sigma\sqrt{\ln d/n}$. With correlated features, Lasso arbitrarily picks one of a group ([[Elastic Net]]). Large coefficients are shrunk (bias): remedies include relaxed lasso (refit OLS on selected set), adaptive lasso, SCAD/MCP.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Selected set unstable across folds | Correlated features | Selection frequency, stability selection | Elastic net |
| At most $n$ nonzeros when $d>n$ | Property of lasso | Count | Elastic net |
| Biased coefficients | Shrinkage | Compare to refit | Relaxed lasso |
| Wrong $\lambda$ for selection vs prediction | CV optimizes prediction | Sparse model too large | One-standard-error rule |

## Pitfalls
Standardize features; p-values after selection are invalid (selective inference needed, [[Multiple Testing Corrections]]); selection does not imply causation.

## Links
Related: [[Ridge Regression]], [[Linear Regression]].
