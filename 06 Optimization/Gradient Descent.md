---
tags: [optimization, fundamentals]
status: complete
---

# Gradient Descent

## Intuition
Move opposite to the gradient, the direction of steepest local decrease, by a small step.

## Definition
$\theta_{t+1}=\theta_t-\eta\nabla f(\theta_t)$ with step size (learning rate) $\eta>0$.

## Mathematics
Assume $f$ is $L$-smooth: $\lVert\nabla f(x)-\nabla f(y)\rVert\le L\lVert x-y\rVert$. Then $f(y)\le f(x)+\nabla f(x)^\top(y-x)+\frac L2\lVert y-x\rVert^2$ (descent lemma). Substituting $y=x-\eta\nabla f(x)$:
$$f(x_{t+1})\le f(x_t)-\eta\big(1-\tfrac{L\eta}2\big)\lVert\nabla f(x_t)\rVert^2.$$
For $\eta\le1/L$ this gives $f(x_{t+1})\le f(x_t)-\frac\eta2\lVert\nabla f\rVert^2$: monotone decrease. Summing over $t$:
- **Nonconvex, smooth:** $\min_{t<T}\lVert\nabla f(x_t)\rVert^2\le\frac{2(f(x_0)-f^*)}{\eta T}$, so gradient norm shrinks as $O(1/\sqrt T)$; this guarantees stationary points, not minima.
- **Convex, smooth, $\eta=1/L$:** $f(x_T)-f^*\le\frac{L\lVert x_0-x^*\rVert^2}{2T}$ (rate $O(1/T)$).
- **$\mu$-strongly convex:** $\lVert x_T-x^*\rVert^2\le(1-\eta\mu)^T\lVert x_0-x^*\rVert^2$ for $\eta\le1/L$, linear (geometric) rate; see [[Convergence Rates]].
- **Divergence:** on a quadratic with curvature $\lambda$, GD diverges when $\eta>2/\lambda$; hence $\eta<2/L$.

## Variants and relations
[[Stochastic Gradient Descent]], [[Momentum and Nesterov]], [[Second-Order Methods]] (curvature-aware steps), [[Proximal Methods and ISTA]] (nonsmooth terms).

## Hyperparameters and complexity
One gradient evaluation per step; cost $O(\text{dim})$ memory beyond the data. The step size is the only parameter, but its right value depends on $L$, usually unknown ([[Learning Rate Selection]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Loss increases | $\eta>2/L$ | Lower $\eta$ | [[Learning Rate Diagnosis]] |
| Very slow progress | Ill-conditioning, tiny $\eta$ | Condition number | Preconditioning, momentum |
| Stalls at nonzero gradient | Saddle or plateau | Hessian eigenvalues | Noise, momentum ([[Loss Landscape Geometry]]) |

## Links
Related: [[Gradient Checking]], [[Training Debugging Playbook]].

## References
- Nesterov (2004). Introductory Lectures on Convex Optimization.
- Boyd and Vandenberghe (2004). Convex Optimization.
