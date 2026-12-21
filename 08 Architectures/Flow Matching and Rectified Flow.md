---
tags: [architectures, generative, flows]
status: complete
---

# Flow Matching and Rectified Flow

## Continuous normalizing flows
A vector field $v_\theta(x,t)$ defines an ODE $\dot x=v_\theta(x,t)$ transporting a base density $p_0$ (noise) to the data density $p_1$ ([[Neural ODEs]], [[Normalizing Flows]]). Classical maximum-likelihood training needs ODE simulation and divergence traces.

## Flow matching
(Lipman et al. 2023.) Regress $v_\theta$ onto a target field that generates a chosen probability path $p_t$; **conditional flow matching** uses per-sample conditional paths, which makes the objective tractable and **simulation-free**: $\mathcal L=\mathbb E_{t,x_1,x_t\sim p_t(\cdot\mid x_1)}\lVert v_\theta(x_t,t)-u_t(x_t\mid x_1)\rVert^2$. Its gradient equals that of the intractable marginal objective. Gaussian paths recover diffusion models as special cases (different time schedules), with the velocity target replacing noise prediction ([[Diffusion Models]]).

## Rectified flow
(Liu et al. 2023.) Linear interpolation path $x_t=(1-t)x_0+tx_1$, with target velocity $x_1-x_0$: learn $v_\theta(x_t,t)$ by $\min\mathbb E\lVert(x_1-x_0)-v_\theta(x_t,t)\rVert^2$. The learned ODE's trajectories can still cross/curve; **reflow** retrains using the model's own (noise, sample) couplings to straighten paths, so fewer ODE steps (even one) suffice. Optimal-transport couplings via minibatch OT (OT-CFM) straighten flows too ([[Wasserstein and Optimal Transport]]). Used in recent large text-to-image models (e.g. Stable Diffusion 3) with transformer backbones.

## Sampling
Integrate the ODE from $t=0$ to 1 with Euler/Heun/adaptive solvers; number of function evaluations vs quality trade-off; guidance applies as in diffusion.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Curved paths need many steps | Coupling crossing | Path curvature | Reflow, OT coupling |
| Blurry few-step samples | Averaged velocity | Step ablation | Distillation, reflow |
| Time-sampling imbalance | Loss weighting | Per-$t$ loss | Logit-normal time sampling |

## Links
Related: [[Score Matching and Score-Based Models]], [[Latent Diffusion]].
