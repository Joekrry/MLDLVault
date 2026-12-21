---
tags: [linear-algebra, calculus, gradients]
status: complete
---

# Matrix Calculus

## Conventions
For scalar $f(x)$, $x\in\mathbb R^n$: gradient $\nabla f\in\mathbb R^n$ (column), Hessian $H_{ij}=\partial^2f/\partial x_i\partial x_j$. For vector function $y=g(x)$, $g:\mathbb R^n\to\mathbb R^m$: Jacobian $J\in\mathbb R^{m\times n}$, $J_{ij}=\partial y_i/\partial x_j$ (numerator layout). Chain rule: $J_{h\circ g}=J_hJ_g$ ([[Chain Rule and Computational Graphs]]). State the layout; texts differ by a transpose.

## Common identities
| $f$ | $\nabla_xf$ |
|---|---|
| $a^\top x$ | $a$ |
| $x^\top Ax$ | $(A+A^\top)x$ ($2Ax$ if symmetric) |
| $\lVert Ax-b\rVert^2$ | $2A^\top(Ax-b)$ |
| $\lVert x\rVert_2$ | $x/\lVert x\rVert$ |
For matrix arguments: $\nabla_X\operatorname{tr}(AX)=A^\top$, $\nabla_X\operatorname{tr}(X^\top AX)=(A+A^\top)X$, $\nabla_X\log\det X=X^{-\top}$, $\nabla_X\operatorname{tr}(X^{-1}A)=-X^{-\top}A^\top X^{-\top}$, $d(X^{-1})=-X^{-1}(dX)X^{-1}$.

## Differential method
Write $df=\operatorname{tr}(G^\top dX)$; then $\nabla_Xf=G$. Tricks: $\operatorname{tr}(ABC)=\operatorname{tr}(BCA)$ (cyclic), $\operatorname{tr}(A)=\operatorname{tr}(A^\top)$, $x^\top Ax=\operatorname{tr}(Axx^\top)$.
Example: $f=\tfrac12\lVert XW-Y\rVert_F^2$: $df=\operatorname{tr}\big((XW-Y)^\top X\,dW\big)$, so $\nabla_Wf=X^\top(XW-Y)$.

## Checking
Verify with finite differences in float64 ([[Gradient Checking]]) and shape-match: gradient has the shape of the argument. This is how backpropagation formulas are derived ([[Backpropagation]]).

## Pitfalls
Layout and transpose errors; treating symmetric constraints (a gradient w.r.t. a symmetric matrix needs symmetrization).

## Links
Related: [[Taylor Expansion]], [[Automatic Differentiation]].
