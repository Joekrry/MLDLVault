---
tags: [probability, limit-theorems]
status: complete
---

# Law of Large Numbers and CLT

## Modes of convergence
Almost sure $\Rightarrow$ in probability $\Rightarrow$ in distribution; $L^p$ convergence implies in probability.

## Law of large numbers
For i.i.d. $X_i$ with finite mean $\mu$: the sample mean $\bar X_n\to\mu$ in probability (weak LLN) and almost surely (strong LLN, Kolmogorov). It justifies Monte Carlo estimates and empirical risk as an estimator of risk ([[Monte Carlo Estimation]]).

## Central limit theorem
For i.i.d. $X_i$ with mean $\mu$ and finite variance $\sigma^2$: $\sqrt n(\bar X_n-\mu)/\sigma\Rightarrow\mathcal N(0,1)$. Error rate $O(1/\sqrt n)$, and the Berry-Esseen bound gives distributional error $\le C\rho/(\sigma^3\sqrt n)$ for third absolute moment $\rho$. Multivariate version: $\sqrt n(\bar X-\mu)\Rightarrow\mathcal N(0,\Sigma)$.
Consequences: Wald confidence intervals $\bar x\pm z\,s/\sqrt n$ ([[Confidence Intervals for Metrics]]); asymptotic normality of MLE ([[Maximum Likelihood Estimation]]); SGD noise approximated as Gaussian.

## Assumptions and failure
- **Independence:** correlated samples reduce effective sample size (e.g. $n_{\text{eff}}=n/(1+2\sum\rho_k)$ for autocorrelated series); MCMC needs this correction.
- **Finite variance:** with infinite variance (Cauchy; some heavy-tailed gradient noise), LLN may fail (Cauchy has no mean) or sums converge to stable laws, not Gaussians.
- Small $n$, skewed or discrete distributions, or rare events (small $p$): normal approximations are poor; use exact or bootstrap intervals ([[Bootstrap and Resampling]]).

## Links
Related: [[Concentration Inequalities]], [[Expectation Variance and Covariance]].
