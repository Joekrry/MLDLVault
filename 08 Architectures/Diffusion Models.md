---
tags: [architectures, generative, diffusion]
status: complete
---

# Diffusion Models

## Forward process
Gradually add Gaussian noise: $q(x_t\mid x_{t-1})=\mathcal N(\sqrt{1-\beta_t}x_{t-1},\beta_tI)$ for $t=1..T$. With $\alpha_t=1-\beta_t$, $\bar\alpha_t=\prod_{s\le t}\alpha_s$ the marginal is closed form: $x_t=\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\,\epsilon$, $\epsilon\sim\mathcal N(0,I)$; $x_T\approx\mathcal N(0,I)$ ([[Multivariate Gaussian]]).

## Reverse process and DDPM loss
Learn $p_\theta(x_{t-1}\mid x_t)=\mathcal N(\mu_\theta(x_t,t),\sigma_t^2I)$. The variational bound simplifies (Ho et al. 2020) to **noise prediction**:
$$\mathcal L_{simple}=\mathbb E_{t,x_0,\epsilon}\big\lVert\epsilon-\epsilon_\theta(x_t,t)\big\rVert^2,$$
with $\mu_\theta=\frac1{\sqrt{\alpha_t}}\big(x_t-\frac{\beta_t}{\sqrt{1-\bar\alpha_t}}\epsilon_\theta\big)$ ([[Variational Inference]]). $\epsilon_\theta$ is a score estimate: $s_\theta=-\epsilon_\theta/\sqrt{1-\bar\alpha_t}$ ([[Score Matching and Score-Based Models]]). Other parameterizations: predict $x_0$ or velocity $v$.

## Sampling
Ancestral sampling with $T\approx1000$ steps is slow. **DDIM** (Song et al. 2021) defines a deterministic non-Markovian sampler using the same trained model, allowing 20–50 steps and enabling latent interpolation/inversion; ODE solvers (DPM-Solver) and distillation (progressive, consistency models) reduce steps further.

## Noise schedules
Linear $\beta_t$ (DDPM), cosine $\bar\alpha_t$ (Nichol and Dhariwal 2021), shifted schedules for high resolution; zero-terminal-SNR fixes leakage of mean brightness. The signal-to-noise ratio $\bar\alpha_t/(1-\bar\alpha_t)$ governs difficulty ([[Learning Rate Schedules]] analogy only).

## Guidance
**Classifier guidance** adds $\nabla_{x_t}\ln p(y\mid x_t)$; **classifier-free guidance** (Ho and Salimans 2022): train conditional and unconditional with condition dropout and sample with $\tilde\epsilon=(1+w)\epsilon_\theta(x_t,c)-w\,\epsilon_\theta(x_t)$, trading diversity for fidelity.

## Architecture
U-Net with time embeddings, residual blocks, self-attention ([[U-Net]]); diffusion transformers (DiT) increasingly; operate in latent space for efficiency ([[Latent Diffusion]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Washed-out/bright bias | Non-zero terminal SNR | $\bar\alpha_T$ | Zero-terminal-SNR schedule |
| Over-saturated, low diversity | Guidance scale high | Sweep $w$ | Lower, dynamic thresholding |
| Artifacts with few steps | Solver error | Compare step counts | Better sampler, distillation |
| Memorization | Small data | Nearest-neighbor retrieval | Deduplicate, regularize |

## Links
Related: [[Flow Matching and Rectified Flow]], [[Diffusion Model Failure Modes]].
