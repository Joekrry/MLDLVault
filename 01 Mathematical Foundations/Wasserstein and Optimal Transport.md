---
tags: [information-theory, optimal-transport, gan]
status: complete
---

# Wasserstein and Optimal Transport

## Kantorovich formulation
Given cost $c(x,y)$, the cheapest way to move mass of $p$ onto $q$: $W_c(p,q)=\inf_{\gamma\in\Pi(p,q)}\mathbb E_{(x,y)\sim\gamma}[c(x,y)]$ over couplings $\gamma$ with marginals $p,q$. With $c=\lVert x-y\rVert^p$, $W_p=(\cdot)^{1/p}$ is a true metric on distributions. $W_1$ is the earth mover's distance.

## Duality
Kantorovich-Rubinstein: $W_1(p,q)=\sup_{\lVert f\rVert_{\text{Lip}}\le1}\mathbb E_p[f]-\mathbb E_q[f]$ ([[Constrained Optimization and Duality]]). The optimal $f$ is a 1-Lipschitz "critic".

## WGAN
Train a critic network $f_w$ under a Lipschitz constraint (weight clipping in the original; gradient penalty or spectral normalization later, [[Weight and Spectral Normalization]]) and minimize the estimated $W_1$ w.r.t. the generator (Arjovsky et al. 2017). Unlike JS, $W_1$ is continuous and gives useful gradients even when supports are disjoint ([[f-Divergences and Jensen-Shannon]]). The practical critic only approximates the constraint, so the loss is a heuristic estimate of $W_1$.

## Sinkhorn
Entropy-regularized OT, $\min_\gamma\langle\gamma,C\rangle-\varepsilon H(\gamma)$, is solved by alternately rescaling rows and columns of $K=e^{-C/\varepsilon}$ (Sinkhorn iterations; Cuturi 2013): $O(n^2)$ per iteration, differentiable, GPU-friendly. Smaller $\varepsilon$ is closer to exact OT but slower and less stable numerically (use log-domain updates).

## Uses
Distribution comparison, domain adaptation, generative modeling, shape/embedding alignment, flow matching.

## Pitfalls
Sample $W$ estimates converge slowly in high dimension (rate $n^{-1/d}$); costs depend on a meaningful metric in input space.

## Links
Related: [[KL Divergence]], [[GAN Training Failures]].
