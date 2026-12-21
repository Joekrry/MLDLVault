---
tags: [analysis, smoothness]
status: complete
---

# Limits, Continuity and Differentiability

## Definitions
$f$ is continuous at $x$ if $f(y)\to f(x)$ as $y\to x$; differentiable if $f(x+h)=f(x)+Df(x)h+o(\lVert h\rVert)$ for a linear map $Df(x)$ (Fréchet derivative). Differentiable implies continuous, not conversely ($\lvert x\rvert$ at 0). Continuously differentiable ($C^1$) functions have continuous gradients.

## Regularity classes used in optimization
| Class | Condition | Consequence |
|---|---|---|
| Lipschitz | $\lvert f(x)-f(y)\rvert\le K\lVert x-y\rVert$ | Bounded sensitivity; gradient norm $\le K$ where it exists |
| $L$-smooth | $\nabla f$ is $L$-Lipschitz | Quadratic upper bound; step size $\le1/L$ ([[Gradient Descent]]) |
| $\mu$-strongly convex | $f-\frac\mu2\lVert\cdot\rVert^2$ convex | Unique minimizer, linear rates ([[Convex Sets and Functions]]) |
| Subdifferentiable | Convex with subgradients | Handles kinks ([[Convex Sets and Functions]]) |

## Subgradients
For convex $f$, $g$ is a subgradient at $x$ if $f(y)\ge f(x)+g^\top(y-x)$ for all $y$; the set $\partial f(x)$ is a singleton iff $f$ is differentiable. For $\lvert x\rvert$ at 0, $\partial f(0)=[-1,1]$; $x^*$ minimizes $f$ iff $0\in\partial f(x^*)$. This is why L1 penalties produce exact zeros and why ReLU's derivative at 0 is a convention.

## ML relevance
ReLU networks are piecewise linear and differentiable almost everywhere; Lipschitz constants control robustness and GAN stability ([[Weight and Spectral Normalization]]). Max-pooling, sorting, rounding have zero or undefined gradients ([[Computational Graphs and Autodiff in Practice]]).

## Pitfalls
Almost-everywhere differentiability does not make autodiff gradients correct subgradients at kinks in general. Smoothness constants are rarely known; empirical estimates only.

## Links
Related: [[Multivariable Calculus]], [[Taylor Expansion]].
