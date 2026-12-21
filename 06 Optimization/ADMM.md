---
tags: [optimization, splitting, distributed]
status: complete
---

# ADMM

## Problem and splitting
The alternating direction method of multipliers solves $\min_{x,z}f(x)+g(z)$ subject to $Ax+Bz=c$ by splitting a hard problem into two easier ones coupled by a constraint.

## Algorithm
Augmented Lagrangian $L_\rho(x,z,y)=f(x)+g(z)+y^\top(Ax+Bz-c)+\frac\rho2\lVert Ax+Bz-c\rVert^2$. Iterate:
1. $x\leftarrow\arg\min_xL_\rho(x,z,y)$
2. $z\leftarrow\arg\min_zL_\rho(x,z,y)$
3. $y\leftarrow y+\rho(Ax+Bz-c)$ (dual ascent)

## Example: Lasso
$\min\tfrac12\lVert Dx-b\rVert^2+\lambda\lVert z\rVert_1$ s.t. $x=z$: the $x$-step is a ridge-type linear solve, the $z$-step is soft-thresholding ([[Proximal Methods and ISTA]]), then update the dual.

## Consensus form
For data split across $N$ machines, $\min\sum_if_i(x_i)$ s.t. $x_i=z$: each machine solves its local problem, a global average sets $z$, and duals enforce agreement. One vector exchange per iteration.

## Properties
Converges for closed proper convex $f,g$ (rate $O(1/t)$ in general); moderate accuracy arrives quickly while high accuracy can be slow. $\rho$ affects speed: adapt by balancing primal and dual residuals. Nonconvex use works heuristically without general guarantees.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Slow convergence | Poor $\rho$, ill-scaled variables | Residual balance | Adaptive $\rho$, rescale |
| Primal and dual residuals disagree | Mismatched scaling | Plot both | Residual balancing |
| Divergence on nonconvex problems | No guarantees | Constraint violation | Different method |

## References
- Boyd et al. (2011). Distributed optimization and statistical learning via the alternating direction method of multipliers. Found. Trends Mach. Learn.

## Links
Related: [[Projected and Constrained Gradient Methods]], [[Federated Learning]].
