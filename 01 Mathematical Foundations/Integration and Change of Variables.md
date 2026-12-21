---
tags: [calculus, densities, flows]
status: complete
---

# Integration and Change of Variables

## Change of variables
For an invertible differentiable map $y=T(x)$ with Jacobian $J_T$, integrals transform as $\int f(y)\,dy=\int f(T(x))\lvert\det J_T(x)\rvert\,dx$.

## Density transformation
If $X\sim p_X$ and $Y=T(X)$, then
$$p_Y(y)=p_X(T^{-1}(y))\,\Big\lvert\det\frac{\partial T^{-1}}{\partial y}\Big\rvert=p_X(x)\,\lvert\det J_T(x)\rvert^{-1}.$$
Log form: $\log p_Y(y)=\log p_X(x)-\log\lvert\det J_T(x)\rvert$. Example: $Y=aX+b$ in one dimension gives $p_Y(y)=\frac1{\lvert a\rvert}p_X(\frac{y-b}a)$.
This is the foundation of normalizing flows, which design $T$ with cheap Jacobian determinants (triangular, coupling layers) ([[Normalizing Flows]]), of the reparameterization trick ([[Sampling Methods]]), and of change of coordinates in Bayesian inference.

## Other tools
Fubini (swap integration order for absolute integrable functions); Gaussian integral $\int e^{-x^2/2}dx=\sqrt{2\pi}$, giving normalizers ([[Multivariate Gaussian]]); polar coordinates; Monte Carlo as integration ([[Monte Carlo Estimation]]).

## Pitfalls
Densities are not probabilities: they transform with the Jacobian, so a probability density depends on the parameterization (the MAP estimate is not invariant to reparameterization, [[Maximum A Posteriori and Bayesian Inference]]). Determinants in high dimension need log-space computation ([[Determinants and Inverses]]).

## Links
Related: [[Random Variables and Distributions]], [[Multivariable Calculus]].
