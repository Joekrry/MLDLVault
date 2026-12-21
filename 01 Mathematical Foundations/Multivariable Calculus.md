---
tags: [calculus, gradients]
status: complete
---

# Multivariable Calculus

## Derivatives
Partial derivative $\partial f/\partial x_i$ varies one coordinate; the **gradient** $\nabla f=(\partial f/\partial x_i)_i$; the **directional derivative** along unit $u$ is $D_uf=\nabla f^\top u$.

## Geometry of the gradient
By Cauchy-Schwarz ([[Norms and Inner Products]]), $D_uf=\lVert\nabla f\rVert\cos\theta$ is largest when $u=\nabla f/\lVert\nabla f\rVert$: the gradient is the direction of steepest ascent, with rate $\lVert\nabla f\rVert$. It is orthogonal to level sets $\{f=c\}$. Steepest descent under another norm gives a different direction (e.g. sign gradient for $\ell_\infty$; natural gradient for Fisher geometry, [[Second-Order Methods]]).

## Jacobian and Hessian
For $g:\mathbb R^n\to\mathbb R^m$, the Jacobian $J$ is the best linear approximation ($g(x+h)\approx g(x)+Jh$). The Hessian $\nabla^2f$ is symmetric when second partials are continuous (Schwarz/Clairaut). Eigenvalues of the Hessian give curvature along eigen-directions ([[Loss Landscape Geometry]]).

## Critical points
$\nabla f=0$ is necessary for an interior local minimum; sufficient with $\nabla^2f\succ0$. Mixed-sign Hessian means a saddle.

## Integrals and Lagrange multipliers
Constrained stationary points satisfy $\nabla f=\lambda\nabla g$ ([[Constrained Optimization and Duality]]).

## Pitfalls
A gradient is a covector: its meaning under change of coordinates or metric changes (steepest descent depends on the norm). Gradients of unnormalized quantities depend on scale; finite-difference checks need float64 ([[Gradient Checking]]).

## Links
Related: [[Matrix Calculus]], [[Chain Rule and Computational Graphs]].
