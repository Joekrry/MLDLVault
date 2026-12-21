---
tags: [probability, moments]
status: complete
---

# Expectation, Variance and Covariance

## Definitions
$\mathbb E[g(X)]=\int g(x)p(x)dx$ (or sum). **Linearity:** $\mathbb E[aX+bY]=a\mathbb E X+b\mathbb E Y$ with no independence needed. $\operatorname{Var}(X)=\mathbb E[(X-\mu)^2]=\mathbb E[X^2]-\mu^2$. $\operatorname{Cov}(X,Y)=\mathbb E[XY]-\mathbb E X\,\mathbb E Y$; correlation $\rho=\frac{\operatorname{Cov}}{\sigma_X\sigma_Y}\in[-1,1]$.

## Key identities
- $\operatorname{Var}(aX+b)=a^2\operatorname{Var}X$; $\operatorname{Var}(X+Y)=\operatorname{Var}X+\operatorname{Var}Y+2\operatorname{Cov}(X,Y)$.
- Independent implies uncorrelated, not conversely ($X$ and $X^2$ for symmetric $X$ are uncorrelated yet dependent).
- Vector case: $\operatorname{Cov}(x)=\mathbb E[(x-\mu)(x-\mu)^\top]$, PSD ([[Positive Definite Matrices]]); $\operatorname{Cov}(Ax)=A\Sigma A^\top$.
- **Tower property:** $\mathbb E[X]=\mathbb E[\mathbb E[X\mid Y]]$. **Law of total variance:** $\operatorname{Var}(X)=\mathbb E[\operatorname{Var}(X\mid Y)]+\operatorname{Var}(\mathbb E[X\mid Y])$ (within plus between); the bias-variance decomposition and ensemble variance arguments follow this pattern ([[Bias-Variance Tradeoff]]).
- Variance of a mean of $n$ i.i.d. variables: $\sigma^2/n$; with pairwise correlation $\rho$: $\rho\sigma^2+\frac{1-\rho}n\sigma^2$, explaining diminishing returns from averaging correlated models.

## Pitfalls
Moments may not exist (Cauchy has no mean); heavy tails make sample means unreliable. Correlation measures linear dependence only ([[Copulas and Dependence]]). Sample variance uses $n-1$ for unbiasedness ([[Estimators Bias and Consistency]]).

## Links
Related: [[Law of Large Numbers and CLT]], [[Multivariate Gaussian]].
