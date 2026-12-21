---
tags: [probability, distributions]
status: complete
---

# Random Variables and Distributions

## Definitions
A random variable $X$ maps outcomes to numbers. **CDF** $F(x)=P(X\le x)$ is nondecreasing, right-continuous, from 0 to 1. Discrete: **PMF** $p(x)=P(X=x)$. Continuous: **PDF** $f=F'$ with $P(a\le X\le b)=\int_a^bf$; $f$ can exceed 1 (density, not probability).

## Joint, marginal, conditional
$p(x,y)$; marginal $p(x)=\int p(x,y)dy$; conditional $p(y\mid x)=\frac{p(x,y)}{p(x)}$. Independence iff $p(x,y)=p(x)p(y)$.

## Transformations
For $Y=g(X)$ with $g$ monotone and differentiable: $f_Y(y)=f_X(g^{-1}(y))\lvert\frac{d}{dy}g^{-1}(y)\rvert$; multivariate version uses the Jacobian determinant ([[Integration and Change of Variables]]). Non-monotone $g$: sum over preimages. **Probability integral transform:** if $X$ has continuous CDF $F$, then $F(X)\sim\mathrm{Uniform}(0,1)$; conversely $F^{-1}(U)\sim F$ ([[Sampling Methods]]).

## Quantile function
$F^{-1}(p)$ underlies quantile regression, VaR, and quantile loss ([[Regression Loss Functions]]).

## Pitfalls
A density is not a probability; densities change under reparameterization (e.g. log transform) while probabilities do not. Mixed discrete-continuous variables need a general measure view.

## Links
Prerequisites: [[Probability Axioms and Conditioning]]. Related: [[Expectation Variance and Covariance]].
