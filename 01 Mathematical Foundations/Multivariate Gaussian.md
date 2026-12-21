---
tags: [probability, gaussian]
status: complete
---

# Multivariate Gaussian

## Definition
$x\sim\mathcal N(\mu,\Sigma)$ with $\Sigma\succ0$: $p(x)=(2\pi)^{-d/2}\lvert\Sigma\rvert^{-1/2}\exp\!\big(-\tfrac12(x-\mu)^\top\Sigma^{-1}(x-\mu)\big)$. The exponent is the squared **Mahalanobis distance**; level sets are ellipsoids with axes along eigenvectors of $\Sigma$ ([[Eigendecomposition]]).

## Properties
- **Affine maps:** $Ax+b\sim\mathcal N(A\mu+b,A\Sigma A^\top)$.
- **Marginals** are Gaussian: drop rows and columns. Uncorrelated jointly Gaussian variables are independent (false for non-Gaussian).
- **Conditionals:** partition $x=(x_a,x_b)$. Then $x_a\mid x_b\sim\mathcal N(\mu_a+\Sigma_{ab}\Sigma_{bb}^{-1}(x_b-\mu_b),\ \Sigma_{aa}-\Sigma_{ab}\Sigma_{bb}^{-1}\Sigma_{ba})$; the covariance is the Schur complement ([[Positive Definite Matrices]]); conditional covariance does not depend on the observed value. This underlies Gaussian processes and Kalman filters.
- **Sampling:** $x=\mu+Lz$, $z\sim\mathcal N(0,I)$, $\Sigma=LL^\top$ (Cholesky).
- **Whitening:** $z=\Sigma^{-1/2}(x-\mu)\sim\mathcal N(0,I)$ (PCA or ZCA whitening).
- Precision matrix $\Lambda=\Sigma^{-1}$: zeros encode conditional independence (Gaussian graphical models).

## MLE
$\hat\mu=\bar x$, $\hat\Sigma=\frac1n\sum(x_i-\bar x)(x_i-\bar x)^\top$ ([[Maximum Likelihood Estimation]]); the unbiased version divides by $n-1$.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Singular $\hat\Sigma$ | $n\le d$ | Shrinkage (Ledoit-Wolf), diagonal/low-rank structure |
| Mahalanobis distances uninformative | Estimated covariance noisy in high $d$ | Regularize |
| Outliers dominate | Non-robust moments | Robust estimators, Student-$t$ |
| Distance concentration | High dimension | Use dimension reduction |

## Links
Related: [[Common Continuous Distributions]], [[Gaussian Processes]].
