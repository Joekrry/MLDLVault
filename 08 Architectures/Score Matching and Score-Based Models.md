---
tags: [architectures, generative, score]
status: complete
---

# Score Matching and Score-Based Models

## Score
$s(x)=\nabla_x\ln p(x)$ — independent of the normalizer $Z$. Learn $s_\theta(x)\approx s(x)$; sample by Langevin dynamics $x\leftarrow x+\tfrac\eta2s_\theta(x)+\sqrt\eta\xi$ ([[Langevin Dynamics]], [[Energy-Based Models]]).

## Score matching
Hyvärinen (2005): minimize the Fisher divergence $\tfrac12\mathbb E_p\lVert s_\theta-\nabla\ln p\rVert^2$. Integration by parts removes the unknown $\nabla\ln p$: $\mathbb E_p[\operatorname{tr}(\nabla_xs_\theta)+\tfrac12\lVert s_\theta\rVert^2]$, which needs Hessian traces (expensive); **sliced** score matching uses random projections.

## Denoising score matching
(Vincent 2011.) Perturb $\tilde x=x+\sigma\epsilon$ and regress onto the score of the perturbation kernel: $\min\mathbb E\lVert s_\theta(\tilde x)+\frac{\tilde x-x}{\sigma^2}\rVert^2$. The minimizer equals the score of the noised data distribution $p_\sigma$; equivalently the denoiser $D(\tilde x)$ satisfies $s=\frac{D(\tilde x)-\tilde x}{\sigma^2}$ (Tweedie's formula; relation to [[Autoencoders]]).

## Noise-conditional score networks
(Song and Ermon 2019.) Low-density regions have inaccurate scores, so Langevin mixes poorly across modes. Train $s_\theta(x,\sigma_i)$ across a ladder of noise levels $\sigma_1>\dots>\sigma_L$ and use annealed Langevin dynamics from high to low noise. Continuous-time generalization: SDE $dx=f\,dt+g\,dW$; reverse-time SDE $dx=[f-g^2\nabla\ln p_t]dt+g\,d\bar W$ with learned scores samples the data (Song et al. 2021) — unifying score-based and diffusion models ([[Diffusion Models]], [[Differential Equations Basics]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Langevin gets stuck in a mode | Poor scores in low-density areas | Mode coverage | Multi-noise annealing |
| Samples noisy | Final noise level too high | Last $\sigma$ | Denoising step |
| Instability at small $\sigma$ | Score magnitude $\propto1/\sigma$ | Loss scaling | Weight by $\sigma^2$ |

## References
- Hyvärinen (2005). Estimation of non-normalized statistical models by score matching. JMLR.
- Vincent (2011). A connection between score matching and denoising autoencoders. Neural Computation.
- Song et al. (2021). Score-based generative modeling through stochastic differential equations. ICLR.

## Links
Related: [[Flow Matching and Rectified Flow]].
