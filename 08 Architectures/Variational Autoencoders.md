---
tags: [architectures, generative, latent-variable]
status: complete
---

# Variational Autoencoders

## Model
Latent variable $z\sim p(z)=\mathcal N(0,I)$, decoder $p_\theta(x\mid z)$ (Gaussian or Bernoulli parameterized by a network), encoder $q_\phi(z\mid x)=\mathcal N(\mu_\phi(x),\operatorname{diag}\sigma_\phi^2(x))$ approximating the intractable posterior (Kingma and Welling 2014).

## Objective
Maximize the ELBO ([[Variational Inference]], [[Stochastic Variational Inference]]):
$$\mathcal L(x)=\mathbb E_{q_\phi(z\mid x)}[\ln p_\theta(x\mid z)]-\mathrm{KL}\big(q_\phi(z\mid x)\Vert p(z)\big)\le\ln p_\theta(x).$$
Reconstruction term plus regularizer pulling the aggregate posterior toward the prior. Gaussian KL in closed form: $\tfrac12\sum(\mu^2+\sigma^2-\ln\sigma^2-1)$ ([[KL Divergence]]). **Reparameterization:** $z=\mu+\sigma\odot\epsilon$, $\epsilon\sim\mathcal N(0,I)$ makes sampling differentiable ([[Sampling Methods]]).

## $\beta$-VAE
Weight the KL: $\mathbb E[\ln p(x\mid z)]-\beta\,\mathrm{KL}$; $\beta>1$ encourages disentangled latents (Higgins et al. 2017) at the cost of reconstruction. Disentanglement is not identifiable without inductive bias or supervision (Locatello et al. 2019). Rate-distortion view: $\beta$ trades rate (KL) against distortion ([[Information Bottleneck]]).

## Issues
- **Posterior collapse:** with a powerful decoder (autoregressive), the model ignores $z$; KL $\to0$. Remedies: KL annealing, free bits, weaker decoder, $\delta$-VAE ([[VAE Failure Modes]]).
- **Blurry samples:** Gaussian likelihood with fixed variance averages modes; learned variance, discrete latents (VQ-VAE), hierarchical VAEs, or adversarial/perceptual losses improve fidelity.
- Latent holes: aggregate posterior mismatches the prior.
Extensions: conditional VAE, IWAE (tighter bound), VQ-VAE (discrete codebook, used by DALL·E and latent diffusion tokenizers, [[Latent Diffusion]]), hierarchical NVAE.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| KL near 0 | Posterior collapse | Active units | Annealing, free bits |
| Blurry images | Likelihood choice | Samples | Better decoder/loss |
| Unstable training | $\sigma$ collapse | Min $\sigma$ | Floor, clamp |

## Links
Related: [[Autoencoders]], [[Probabilistic PCA and Factor Analysis]].
