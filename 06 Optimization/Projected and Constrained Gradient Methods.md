---
tags: [optimization, constrained]
status: complete
---

# Projected and Constrained Gradient Methods

## Projected gradient descent
For $\min_{x\in C}f(x)$ with convex closed $C$: $x_{t+1}=\Pi_C\big(x_t-\eta\nabla f(x_t)\big)$, where $\Pi_C(v)=\arg\min_{x\in C}\lVert x-v\rVert$. Same rates as unconstrained GD for convex smooth $f$ with $\eta\le1/L$ ([[Gradient Descent]]); it is proximal gradient with $h$ the indicator of $C$ ([[Proximal Methods and ISTA]]).
Easy projections: box $\to$ clipping; $\ell_2$ ball $\to$ rescaling; simplex $\to$ sorting-based projection in $O(n\log n)$; PSD cone $\to$ eigenvalue truncation.

## Frank-Wolfe (conditional gradient)
When projection is expensive but linear minimization over $C$ is cheap: $s_t=\arg\min_{s\in C}\nabla f(x_t)^\top s$, $x_{t+1}=(1-\gamma_t)x_t+\gamma_ts_t$, $\gamma_t=\frac2{t+2}$ (Frank and Wolfe 1956; Jaggi 2013). Iterates stay feasible as convex combinations, with $O(1/t)$ convergence and sparse iterates for $\ell_1$-ball or simplex constraints (at most $t$ nonzero vertices).

## Other approaches
Penalty and barrier (interior-point) methods, augmented Lagrangian methods ([[ADMM]]), and reparameterization (softmax for a simplex, $\tanh$ for bounds).

## Uses in ML
Weight-norm constraints, adversarial perturbations within an $\ell_p$ ball (projected gradient attacks), fairness constraints, simplex-valued parameters, trust regions.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Iterates stuck on boundary | Active constraints | Multipliers | Expected; check KKT conditions |
| Frank-Wolfe slow near optimum | Zig-zag between vertices | Duality gap $\nabla f^\top(x-s)$ | Away steps |
| Projection ambiguous | Nonconvex set | Set convexity | Local methods |

## References
- Jaggi (2013). Revisiting Frank-Wolfe: projection-free sparse convex optimization. ICML.
- Boyd and Vandenberghe (2004). Convex Optimization.

## Links
Related: [[Coordinate Descent]], [[Gradient Clipping]].
