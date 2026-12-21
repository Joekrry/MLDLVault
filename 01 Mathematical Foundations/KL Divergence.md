---
tags: [information-theory, divergence]
status: complete
---

# KL Divergence

## Definition
$\mathrm{KL}(p\Vert q)=\sum_xp(x)\ln\frac{p(x)}{q(x)}=\mathbb E_p\big[\ln\frac pq\big]$. Properties: $\ge0$ with equality iff $p=q$ a.e. (Jensen: $-\mathbb E_p\ln\frac qp\ge-\ln\mathbb E_p\frac qp\ge0$); not symmetric; not a metric; infinite if $q$ has zero mass where $p$ has positive mass.

## Closed forms
Gaussians in 1D: $\mathrm{KL}(\mathcal N(\mu_1,\sigma_1^2)\Vert\mathcal N(\mu_2,\sigma_2^2))=\ln\frac{\sigma_2}{\sigma_1}+\frac{\sigma_1^2+(\mu_1-\mu_2)^2}{2\sigma_2^2}-\frac12$. VAE regularizer: $\mathrm{KL}(\mathcal N(\mu,\sigma^2)\Vert\mathcal N(0,1))=\tfrac12(\mu^2+\sigma^2-\ln\sigma^2-1)$.

## Forward versus reverse
Fitting $q$ to $p$:
- **Forward** $\mathrm{KL}(p\Vert q)$ (maximum likelihood): penalizes $q$ missing mass where $p$ has it, so $q$ is **mode-covering** (spreads over all modes, may place mass between them).
- **Reverse** $\mathrm{KL}(q\Vert p)$ (variational inference): penalizes $q$ placing mass where $p$ is small, so $q$ is **mode-seeking** (locks onto one mode, underestimates variance) ([[Variational Inference]]).

## Local geometry
For nearby distributions $\mathrm{KL}(p_\theta\Vert p_{\theta+d})\approx\tfrac12d^\top F(\theta)d$ with Fisher information ([[Fisher Information and Cramer-Rao Bound]]); gives natural gradient and trust regions (TRPO, PPO).

## Uses
Maximum likelihood, VAEs, knowledge distillation, RL policy regularization, drift detection ([[Distribution Shift Detection]]), mutual information $I(X;Y)=\mathrm{KL}(p(x,y)\Vert p(x)p(y))$ ([[Mutual Information]]).

## Pitfalls
Support mismatch makes KL infinite (motivating Jensen-Shannon and Wasserstein, [[f-Divergences and Jensen-Shannon]], [[Wasserstein and Optimal Transport]]); estimating KL from samples in high dimensions is hard.

## Links
Related: [[Entropy and Cross-Entropy]].
