---
tags: [probability, dependence, copulas]
status: complete
---

# Copulas and Dependence

## Correlation versus dependence
Pearson correlation measures linear association only: $Y=X^2$ with symmetric $X$ has correlation 0 yet is fully dependent. It also depends on marginals and is undefined without finite variance.

## Rank correlation
Spearman's $\rho_s$ is the Pearson correlation of ranks; Kendall's $\tau=\frac{\#\text{concordant}-\#\text{discordant}}{\binom n2}$. Both are invariant to monotone transformations of each variable and capture any monotone relationship.

## Copulas
**Sklar's theorem:** any joint CDF decomposes as $F(x_1,\dots,x_d)=C\big(F_1(x_1),\dots,F_d(x_d)\big)$ with $C$ a copula (joint CDF on $[0,1]^d$ with uniform marginals). Copulas separate dependence from marginals. Examples: Gaussian copula (elliptical, no tail dependence), Student-$t$ copula (symmetric tail dependence), Clayton (lower tail), Gumbel (upper tail). Rank correlations depend only on the copula.

## Use in ML
Modeling dependent features and synthetic tabular data; multivariate extremes and risk; mutual information invariant to marginals equals the negative copula entropy ([[Mutual Information]]).

## Other dependence measures
Mutual information (any dependence, [[Mutual Information]]), distance correlation (zero iff independent), HSIC (kernel-based).

## Pitfalls
The Gaussian copula famously underestimated joint tail risk in finance; dependence estimated from small samples is noisy; correlation of ranks is not causal ([[Causal Inference Basics]]).

## Links
Related: [[Expectation Variance and Covariance]], [[Multivariate Gaussian]].
