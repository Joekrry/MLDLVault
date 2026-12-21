---
tags: [architectures, continuous-depth, ode]
status: complete
---

# Neural ODEs

## Model
A residual network $h_{l+1}=h_l+f_\theta(h_l)$ is an Euler step of $\frac{dh}{dt}=f_\theta(h(t),t)$. Neural ODEs (Chen et al. 2018) take the continuous limit: output $h(T)=h(0)+\int_0^Tf_\theta(h(t),t)dt$ computed by a black-box adaptive ODE solver (Runge-Kutta, Dormand-Prince) ([[Differential Equations Basics]], [[Residual Connections]]).

## Adjoint method
To avoid storing solver internals, define the adjoint $a(t)=\partial\mathcal L/\partial h(t)$, which satisfies $\frac{da}{dt}=-a(t)^\top\frac{\partial f}{\partial h}$; gradients w.r.t. parameters: $\frac{d\mathcal L}{d\theta}=-\int_T^0a(t)^\top\frac{\partial f}{\partial\theta}dt$. Solve the augmented system $(h,a,\partial\mathcal L/\partial\theta)$ **backward in time** with another ODE solve: **constant memory** in the number of solver steps (vs $O(\text{steps})$ for backprop through the solver), at the cost of re-integrating $h$ backward (reverse trajectories may drift numerically) ([[Backpropagation]], [[Automatic Differentiation]]).

## Properties
Adaptive computation (more steps where dynamics are stiff), trade accuracy vs speed via tolerance, invertible continuous-depth transformations (continuous normalizing flows, FFJORD: $\frac{d\ln p}{dt}=-\operatorname{tr}\frac{\partial f}{\partial h}$, [[Normalizing Flows]], [[Flow Matching and Rectified Flow]]), natural for irregularly sampled time series (latent ODEs, neural CDEs). Limits: ODE flows preserve topology (trajectories cannot cross), so some maps need extra dimensions (augmented NODEs); training is slower than discrete networks; number of function evaluations grows during training; stiffness.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| NFE blows up | Stiff learned dynamics | NFE per epoch | Regularize dynamics, weight decay |
| Gradient mismatch | Reverse-solve error | Compare to direct backprop | Tighter tolerance, checkpointing |
| Cannot fit crossing maps | Topological constraint | Toy tests | Augment dimension |

## Links
Related: [[State Space Models and Mamba]], [[Diffusion Models]].
