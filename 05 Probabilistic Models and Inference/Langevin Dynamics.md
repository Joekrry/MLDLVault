---
tags: [probabilistic-models, sampling, sde]
status: complete
---

# Langevin Dynamics

## Continuous dynamics
The overdamped Langevin SDE $dx=\nabla\ln\pi(x)\,dt+\sqrt2\,dW_t$ has stationary distribution $\pi$ ([[Stochastic Processes]], [[Differential Equations Basics]]): the drift pushes toward high density, noise provides exploration. Under log-concavity of $\pi$ it converges exponentially fast.

## Discretization
**Unadjusted Langevin algorithm (ULA):** $x_{t+1}=x_t+\eta\nabla\ln\pi(x_t)+\sqrt{2\eta}\,\xi_t$, $\xi\sim\mathcal N(0,I)$. It has discretization bias of order depending on $\eta$; **MALA** adds a Metropolis accept/reject step to remove it ([[MCMC]]).

## SGLD
Stochastic gradient Langevin dynamics (Welling and Teh 2011): replace $\nabla\ln\pi$ by a minibatch estimate and use decaying step sizes $\eta_t$ (with $\sum\eta_t=\infty$, $\sum\eta_t^2<\infty$): $\theta_{t+1}=\theta_t+\tfrac{\eta_t}2\big(\nabla\ln p(\theta)+\tfrac Nn\sum_{i\in B}\nabla\ln p(x_i\mid\theta)\big)+\sqrt{\eta_t}\xi_t$. Interpolates between SGD (large gradient noise, early) and posterior sampling (injected noise dominates later), enabling scalable Bayesian inference ([[Bayesian Neural Networks]], [[Stochastic Gradient Descent]]). Practical caveats: stochastic-gradient noise is not exactly isotropic Gaussian; small steps are needed; samples are correlated.

## Link to diffusion models and score matching
The drift $\nabla_x\ln p(x)$ is the **score**. Sampling with Langevin dynamics using a learned score $s_\theta(x)\approx\nabla\ln p(x)$ underlies score-based generative modeling; diffusion models correspond to reverse-time SDEs with learned scores ([[Diffusion Models]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Biased samples | Step size too large (ULA) | MALA, smaller $\eta$ |
| Slow mixing | Ill-conditioned target | Preconditioning (pSGLD), HMC |
| Mode trapping | Multimodal | Cyclical step sizes, tempering |

## Links
Related: [[Hamiltonian Monte Carlo]], [[Sampling Methods]].
