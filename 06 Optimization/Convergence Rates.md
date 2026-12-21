---
tags: [optimization, theory]
status: complete
---

# Convergence Rates

## Vocabulary
| Rate | Form | Iterations to reach $\varepsilon$ |
|---|---|---|
| Sublinear | $f_t-f^*\le C/t$ or $C/\sqrt t$ | $O(1/\varepsilon)$ or $O(1/\varepsilon^2)$ |
| Linear (geometric) | $f_t-f^*\le C\rho^t$, $\rho<1$ | $O(\log(1/\varepsilon)/\log(1/\rho))$ |
| Superlinear / quadratic | error exponent grows | very few iterations near optimum |

## Smoothness, strong convexity, condition number
$f$ is $L$-smooth if gradients are $L$-Lipschitz, $\mu$-strongly convex if $f(y)\ge f(x)+\nabla f(x)^\top(y-x)+\frac\mu2\lVert y-x\rVert^2$. The condition number is $\kappa=L/\mu$. For a quadratic $f=\tfrac12x^\top Ax$, $L=\lambda_{\max}$, $\mu=\lambda_{\min}$, $\kappa$ is the eigenvalue ratio.

## Rates by method (convex, smooth)
| Method | Convex | Strongly convex |
|---|---|---|
| Gradient descent | $O(1/t)$ | $\big(1-1/\kappa\big)^t$, needs $O(\kappa\log\tfrac1\varepsilon)$ iterations |
| Nesterov accelerated | $O(1/t^2)$ | $\big(1-1/\sqrt\kappa\big)^t$, $O(\sqrt\kappa\log\tfrac1\varepsilon)$ |
| SGD (bounded variance) | $O(1/\sqrt t)$ | $O(1/t)$ with decaying step |
| Newton | quadratic local convergence | quadratic local, independent of $\kappa$ near optimum |

Nesterov's rates match lower bounds for first-order methods in these classes (Nemirovski and Yudin; Nesterov 2004), so $\kappa$ versus $\sqrt\kappa$ is unimprovable for gradient methods on the class.

## Derivation: GD on a quadratic
With $\eta$ and error $e_t=x_t-x^*$, $e_{t+1}=(I-\eta A)e_t$. Each eigen-direction contracts by $\lvert1-\eta\lambda_i\rvert$. The best $\eta=\frac2{L+\mu}$ gives contraction $\frac{\kappa-1}{\kappa+1}$, so slow directions (small $\lambda$) limit progress while the largest $\lambda$ limits $\eta$.

## Relevance to deep learning
Neural network losses are nonconvex, and these rates describe local behavior near minima or idealized models. Ill-conditioning (a wide Hessian spectrum) still explains slow training and motivates normalization, adaptive methods and preconditioning ([[Preconditioned Optimizers]], [[Plateaus and Slow Convergence]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Zig-zagging, slow | Large $\kappa$ | Curvature estimate | Momentum, preconditioning |
| Rates not observed | Assumptions violated | Nonconvexity, stochasticity | Use empirical curves |

## Links
Prerequisites: [[Gradient Descent]]. Related: [[Momentum and Nesterov]].
