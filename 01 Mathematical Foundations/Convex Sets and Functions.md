---
tags: [analysis, convexity, optimization]
status: complete
---

# Convex Sets and Functions

## Definitions
A set $C$ is convex if $x,y\in C\Rightarrow tx+(1-t)y\in C$ for $t\in[0,1]$. A function $f$ is convex if its domain is convex and $f(tx+(1-t)y)\le tf(x)+(1-t)f(y)$.

## Characterizations
- First order: $f(y)\ge f(x)+\nabla f(x)^\top(y-x)$ for differentiable $f$ (tangent below graph).
- Second order: $\nabla^2f\succeq0$ everywhere. Strongly convex: $\nabla^2f\succeq\mu I$.
- **Jensen's inequality:** $f(\mathbb E[X])\le\mathbb E[f(X)]$ for convex $f$; it yields $\mathrm{KL}\ge0$ and the ELBO bound ([[KL Divergence]], [[Variational Inference]]).

## Key properties
Every local minimum of a convex function is global; the minimizer set is convex; sums and nonnegative scalings of convex functions are convex; the pointwise maximum is convex; composition with an affine map preserves convexity. Examples: norms, $-\log$, log-sum-exp, logistic loss, squared error; $\log\det$ is concave on PD matrices.
Convex problems: convex objective, convex feasible set ([[Constrained Optimization and Duality]]).

## ML relevance
Linear and logistic regression, SVMs, lasso are convex; neural network training is not. Convex theory still informs rates ([[Convergence Rates]]), regularizer design, and local analysis near minima.

## Pitfalls
Nonconvex does not mean untrainable: neural networks train well with SGD despite nonconvexity. Convex loss on nonconvex parameterization (e.g. low-rank factors) is nonconvex in the factors.

## Links
Related: [[Limits Continuity and Differentiability]], [[Norms and Inner Products]].
