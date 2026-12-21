---
tags: [analysis, functionals, variational]
status: complete
---

# Calculus of Variations

## Idea
Optimize over functions: a functional $J[f]=\int L(x,f,f')\,dx$ is extremized by $f$ satisfying the **Euler-Lagrange equation**
$$\frac{\partial L}{\partial f}-\frac{d}{dx}\frac{\partial L}{\partial f'}=0.$$
The functional derivative $\frac{\delta J}{\delta f(x)}$ is defined by $J[f+\epsilon\eta]=J[f]+\epsilon\int\frac{\delta J}{\delta f}\eta\,dx+O(\epsilon^2)$ for test functions $\eta$ vanishing at the boundary.

## Examples
- Shortest path between points: $L=\sqrt{1+f'^2}$ gives straight lines.
- **Maximum entropy density** with fixed mean and variance: maximize $-\int p\ln p$ plus Lagrange terms; $\frac{\delta}{\delta p}$ gives $-\ln p-1-\lambda_0-\lambda_1x-\lambda_2x^2=0$, so $p$ is Gaussian ([[Maximum Entropy Principle]]).
- **Variational inference:** maximize the ELBO $\int q\ln\frac{p(x,z)}{q(z)}dz$ over distributions $q$; the optimal unconstrained $q$ is the posterior ([[Variational Inference]]).
- Smoothing splines, Gaussian process/RKHS regression, energy-based models, optimal control, and the optimal policy in KL-regularized RL.

## Pitfalls
Existence and regularity of minimizers are not guaranteed; numerical solutions restrict $q$ or $f$ to parametric families, creating approximation gaps (the "variational gap").

## Links
Related: [[Constrained Optimization and Duality]], [[Differential Equations Basics]].
