---
tags: [optimization, second-order]
status: complete
---

# Second-Order Methods

## Newton's method
Minimize the local quadratic model $f(\theta+d)\approx f+g^\top d+\tfrac12d^\top Hd$. Setting the gradient to zero gives $d=-H^{-1}g$: $\theta_{t+1}=\theta_t-H^{-1}g$. It converges quadratically near a minimum with positive definite $H$ and is invariant to affine reparameterization (so condition number does not slow it down), but costs $O(n^2)$ memory and $O(n^3)$ time for $n$ parameters, and $H$ can be indefinite in nonconvex problems, where the step may ascend or head to saddles.

## Practical fixes
- **Damping (Levenberg-Marquardt):** solve $(H+\lambda I)d=-g$; large $\lambda$ gives gradient descent, small $\lambda$ Newton.
- **Trust region or line search** to control step size.
- **Hessian-free methods:** solve $Hd=-g$ approximately by conjugate gradient using Hessian-vector products, which cost about two backward passes ([[Conjugate Gradient]], Martens 2010).

## Gauss-Newton and Fisher
For least squares $f=\tfrac12\lVert r(\theta)\rVert^2$ with Jacobian $J$: $H=J^\top J+\sum_ir_i\nabla^2r_i$. Dropping the second term gives the Gauss-Newton matrix $J^\top J$, positive semidefinite. For a probabilistic model with log-likelihood $\ell$, the Fisher information $F=\mathbb E[\nabla\ell\nabla\ell^\top]$ equals the Gauss-Newton matrix for exponential-family outputs with canonical links.

## Natural gradient
Steepest descent under the KL geometry of the model's output distribution: $d=-F^{-1}g$ (Amari 1998), invariant to reparameterization of the model. Natural gradient with the Fisher is an approximate second-order method; see [[Preconditioned Optimizers]] for tractable approximations (K-FAC).

## Why not used directly in deep learning
Parameter counts of millions to billions make dense $H$ infeasible, mini-batch noise corrupts curvature estimates, and indefinite curvature complicates steps. Adaptive methods are diagonal approximations ([[AdaGrad and RMSProp]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Step goes uphill | Indefinite $H$ | Eigenvalues, $d^\top g$ | Damping, Gauss-Newton |
| Unstable with noisy batches | Noisy curvature | Larger batch for curvature | Averaging |
| Too slow per step | Cost of solves | Profile | Hessian-free, [[Quasi-Newton and L-BFGS]] |

## References
- Nocedal and Wright (2006). Numerical Optimization.
- Martens (2010). Deep learning via Hessian-free optimization. ICML.
- Amari (1998). Natural gradient works efficiently in learning. Neural Computation.

## Links
Related: [[Gradient Descent]], [[Convergence Rates]], [[Loss Landscape Geometry]].
