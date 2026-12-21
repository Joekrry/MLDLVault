---
tags: [data, features, regression]
status: complete
---

# Multicollinearity

## Definition
Strong linear dependence among predictors. Perfect collinearity (e.g. dummy-variable trap, duplicated or derived features) makes $X^\top X$ singular; near collinearity makes it ill-conditioned ([[Condition Number and Numerical Linear Algebra]]).

## Effects
For OLS, $\operatorname{Var}(\hat\beta_j)=\frac{\sigma^2}{(1-R_j^2)\sum(x_{ij}-\bar x_j)^2}$ where $R_j^2$ is the $R^2$ of regressing feature $j$ on the others: variance is inflated by the **variance inflation factor** $\text{VIF}_j=\frac1{1-R_j^2}$. Consequences: unstable, large-magnitude coefficients with opposite signs; wide confidence intervals; non-significant individual tests despite good overall fit; sensitivity to small data changes; unreliable interpretation of individual coefficients ([[Linear Regression]], [[Regression Diagnostics]]). **Predictions within the training distribution are largely unaffected**; extrapolation along the collinear direction is poor.

## Detection
Correlation matrix and clustering of correlated features; VIF (concern at >5–10); condition number/condition indices of the scaled design matrix, eigenvalues near zero of the correlation matrix ([[Eigendecomposition]]); unstable coefficients across resamples.

## Remedies
Drop or combine redundant features (averages, ratios, PCA components: [[Principal Component Analysis]]); regularization: **ridge** shrinks along low-variance directions and stabilizes ([[Ridge Regression]]), elastic net groups correlated features ([[Elastic Net]]); center variables before creating polynomial/interaction terms; collect more varied data; remove dummy trap. For prediction only, collinearity is often benign; for inference/interpretation it is a problem. Trees and neural nets tolerate it but split importance among correlated features ([[Random Forests]], [[Feature Selection]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Coefficients flip sign across samples | Collinearity | Ridge, drop features |
| Singular matrix error | Perfect dependence | Remove dummy trap/duplicates |
| Misleading importance | Importance shared | Grouped importance |

## Links
Related: [[Categorical Encoding]], [[Feature Engineering]].
