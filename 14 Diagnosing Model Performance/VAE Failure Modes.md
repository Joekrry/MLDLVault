---
tags: [diagnostics, vae, failure-modes]
status: complete
---

# VAE Failure Modes

| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Posterior collapse** | Powerful decoder ignores $z$; $q(z\mid x)\approx p(z)$, KL $\to0$ | KL per dimension near 0 ("active units" count via $\operatorname{Var}_x[\mathbb E_q z]$ > threshold); reconstructions independent of $z$ | KL annealing/warm-up, free bits, weaker/non-autoregressive decoder, $\beta<1$, lag-inference (aggressive encoder training) ([[Variational Autoencoders]]) |
| **Blurry samples** | Gaussian likelihood with fixed variance averages possibilities; KL regularization | Visual quality, FID | Learned variance, perceptual/adversarial losses (VAE-GAN), discrete latents (VQ-VAE), hierarchical VAEs, latent diffusion prior ([[Latent Diffusion]]) |
| **Holes in latent space / prior mismatch** | Aggregate posterior $\ne p(z)$ | Samples from prior decode poorly vs encoded samples | Flexible priors, flows, two-stage VAEs, higher-capacity encoders |
| **Variance collapse / instability** | Decoder variance $\to0$, likelihood unbounded | NaN, huge ELBO | Floor/clamp variance, discretized likelihoods |
| **Entangled latents / unidentifiable disentanglement** | No inductive bias | Disentanglement metrics vary across seeds (Locatello et al. 2019) | Supervision, weak labels |
| **ELBO gap** | Amortization/approximation gap | Compare IWAE bound vs ELBO | Importance weighting, iterative refinement ([[Stochastic Variational Inference]]) |
| **Reconstruction–KL trade-off mis-set** | $\beta$ too large (underfit) or small (poor sampling) | Rate-distortion curve | Tune $\beta$, report both terms ([[Information Bottleneck]]) |
| **Outlier sensitivity** | MSE likelihood | Reconstruction of outliers | Robust likelihood |
| **Likelihood vs sample quality mismatch** | ELBO favors blurry high-likelihood | Compare ELBO and FID | Use appropriate evaluation |

## Diagnostic workflow
Log reconstruction and KL separately (total and per dimension), active-unit count, sample grids from prior and posterior reconstructions, ELBO on validation data; check KL annealing schedule and decoder capacity.

## Links
Related: [[Autoencoders]], [[Overconfidence and OOD Behavior]].
