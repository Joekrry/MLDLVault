---
tags: [supervised, linear-models, features]
status: complete
---

# Polynomial Regression and Basis Expansion

## Idea
Linear in parameters, nonlinear in inputs: $f(x)=\sum_{j=1}^M w_j\phi_j(x)$ with fixed basis $\phi_j$ (polynomials $x^j$, Fourier, RBF, splines). Fit by OLS or ridge on the transformed design matrix ([[Linear Regression]]). Multivariate polynomials of degree $p$ in $d$ variables have $\binom{d+p}p$ terms, exploding quickly; interactions can be handled implicitly by kernels ([[Kernel Trick and Mercer Theorem]]).

## Conditioning
Monomials $x,x^2,\dots,x^p$ are nearly collinear on $[0,1]$: the Vandermonde design matrix has condition number growing exponentially in $p$ ([[Condition Number and Numerical Linear Algebra]]). Use centered/scaled inputs and orthogonal bases (Legendre, Chebyshev), or regularization.

## Runge phenomenon
Interpolating equispaced points with a high-degree polynomial causes large oscillations near the edges of the interval (Runge's function $\frac1{1+25x^2}$); Chebyshev nodes mitigate it. In regression, high degree overfits and extrapolates wildly, since polynomials diverge outside the training range.

## Choosing complexity
Select degree $p$ or regularization strength via validation curves ([[Validation Curves]], [[Cross-Validation]]); typical U-shaped curve ([[Bias-Variance Tradeoff]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Wild edge oscillation | High degree | Plot fit | Lower degree, splines ([[Splines and GAMs]]) |
| Unstable coefficients | Collinear monomials | Condition number | Orthogonal basis, ridge |
| Terrible extrapolation | Polynomial growth | Range of inputs | Restrict domain; other bases |

## Links
Related: [[Ridge Regression]], [[Radial Basis Function Networks]].
