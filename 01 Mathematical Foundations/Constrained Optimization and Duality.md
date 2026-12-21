---
tags: [optimization, duality, kkt]
status: complete
---

# Constrained Optimization and Duality

## Problem and Lagrangian
$\min f(x)$ s.t. $g_i(x)\le0$, $h_j(x)=0$. Lagrangian $\mathcal L(x,\lambda,\nu)=f+\sum\lambda_ig_i+\sum\nu_jh_j$ with $\lambda\ge0$. Dual function $d(\lambda,\nu)=\inf_x\mathcal L$ is concave and lower-bounds the optimum (weak duality: $d^*\le p^*$ always). The dual problem maximizes $d$.

## Strong duality and KKT
For convex problems satisfying Slater's condition (a strictly feasible point), strong duality $d^*=p^*$ holds. KKT conditions at an optimum:
1. Stationarity: $\nabla f+\sum\lambda_i\nabla g_i+\sum\nu_j\nabla h_j=0$
2. Primal feasibility
3. Dual feasibility: $\lambda_i\ge0$
4. Complementary slackness: $\lambda_ig_i(x)=0$
For convex problems with strong duality, KKT is necessary and sufficient.

## Example: SVM
Hard-margin SVM $\min\frac12\lVert w\rVert^2$ s.t. $y_i(w^\top x_i+b)\ge1$ has dual $\max_\alpha\sum\alpha_i-\frac12\sum\alpha_i\alpha_jy_iy_jx_i^\top x_j$ s.t. $\alpha\ge0$, $\sum\alpha_iy_i=0$, with $w=\sum\alpha_iy_ix_i$; complementary slackness makes only support vectors have $\alpha_i>0$, and the dual depends on data only through inner products, enabling kernels ([[Support Vector Machines]]).

## Equality-constrained example
Minimizing $\lVert x\rVert^2$ s.t. $a^\top x=b$ gives $x=\frac{b}{\lVert a\rVert^2}a$ via stationarity.

## Pitfalls
Nonconvex problems have a duality gap; KKT is then only necessary under constraint qualifications. Multipliers give sensitivity: $\lambda_i$ is the rate of change of the optimum with the constraint level.

## Links
Related: [[Convex Sets and Functions]], [[Projected and Constrained Gradient Methods]], [[ADMM]].
