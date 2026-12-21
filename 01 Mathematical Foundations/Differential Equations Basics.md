---
tags: [analysis, odes, numerics]
status: complete
---

# Differential Equations Basics

## ODEs
$\dot y=f(t,y)$, $y(0)=y_0$. Existence and uniqueness (Picard-Lindelöf) hold when $f$ is Lipschitz in $y$. Linear system $\dot y=Ay$ has solution $y(t)=e^{At}y_0$; it is stable iff all eigenvalues of $A$ have negative real part ([[Eigendecomposition]]).

## Numerical solvers
| Method | Update | Order |
|---|---|---|
| Euler | $y_{n+1}=y_n+hf(t_n,y_n)$ | 1 |
| Midpoint / Heun | Evaluate slope at midpoint or average | 2 |
| Runge-Kutta 4 | Weighted average of four slopes | 4 |
| Implicit Euler | $y_{n+1}=y_n+hf(t_{n+1},y_{n+1})$ | 1, stable for stiff problems |
Local error scales as $O(h^{p+1})$, global error $O(h^p)$. For $\dot y=-\lambda y$, explicit Euler is stable only if $h<2/\lambda$: the same condition as gradient descent with $\eta<2/L$.

## Links to ML
- **Gradient flow:** $\dot\theta=-\nabla f(\theta)$; gradient descent is its explicit Euler discretization with $h=\eta$ ([[Gradient Descent]]).
- **ResNets and Neural ODEs:** $x_{l+1}=x_l+F(x_l)$ is Euler for $\dot x=F(x,t)$; Neural ODEs parameterize $F$ and use adjoint-based backprop (Chen et al. 2018).
- **Diffusion and flow models:** forward SDE/ODE and the probability-flow ODE generate samples ([[Diffusion Models]]).
- Momentum corresponds to a second-order ODE (heavy ball with friction).

## Pitfalls
Stiff systems (widely separated time scales) force tiny steps for explicit solvers; solver tolerance and step control change learned dynamics in Neural ODEs.

## Links
Related: [[Calculus of Variations]], [[Stochastic Processes]].
