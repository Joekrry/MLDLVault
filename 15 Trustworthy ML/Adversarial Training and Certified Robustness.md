---
tags: [trustworthy-ml, robustness, certification]
status: complete
---

# Adversarial Training and Certified Robustness

## Adversarial training
Min-max (Madry et al. 2018): $\min_\theta\ \mathbb E_{(x,y)}\Big[\max_{\lVert\delta\rVert\le\epsilon}\mathcal L(f_\theta(x+\delta),y)\Big]$. Inner maximization approximated by PGD (multi-step) or FGSM with random init ("fast AT"); outer minimization by SGD on the adversarial examples (Danskin's theorem: gradient at the maximizer). Costs $K+1$ forward-backward passes ([[Projected and Constrained Gradient Methods]]).
Trade-offs and issues: **robust-vs-standard accuracy trade-off**; larger models and more data (including unlabeled/synthetic data) help; **robust overfitting** (robust test accuracy peaks early then declines; use early stopping, weight averaging, [[Early Stopping]], [[Weight Averaging]]); **catastrophic overfitting** with single-step FGSM training; TRADES (explicit trade-off with KL term; [[KL Divergence]]); generalizes poorly across threat models; compute cost.

## Certified robustness
Provable guarantees that no perturbation within the radius changes the prediction:
- **Interval bound propagation (IBP)** and convex relaxations (CROWN, LP/SDP): propagate bounds through layers; tight for small networks; loose for large ones; training with the bounds (certified training).
- **Lipschitz-based:** if $f$ has margin $m(x)$ and Lipschitz constant $L$, prediction is constant within radius $m(x)/(\sqrt2L)$; spectrally normalized or orthogonal layers ([[Weight and Spectral Normalization]]).
- **Randomized smoothing** (Cohen et al. 2019): smoothed classifier $g(x)=\arg\max_cP_{\eta\sim\mathcal N(0,\sigma^2I)}(f(x+\eta)=c)$; if the top class has probability $p_A\ge\underline p_A$ (lower confidence bound via Monte Carlo, [[Confidence Intervals for Metrics]]), $g$ is robust within $\ell_2$ radius $R=\sigma\,\Phi^{-1}(\underline p_A)$ (Neyman-Pearson argument; [[Multivariate Gaussian]]). Scales to ImageNet; certified radius modest; inference needs many samples; certifies only the smoothed model; $\ell_2$ (and extensions) threat models.

## Practice
State the threat model, evaluate with strong adaptive attacks, report certified accuracy at radii; combine adversarial training with data augmentation; do not rely on heuristic defenses without attack evaluation ([[Adversarial Examples]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Robust accuracy drops late in training | Robust overfitting | Robust val curve | Early stop, averaging |
| Certified radius tiny | Weak base model/noise level | $p_A$ distribution | Noise-augmented training |
| Clean accuracy collapses | Too large $\epsilon$ | Tradeoff sweep | Smaller $\epsilon$, TRADES |

## Links
Related: [[Out-of-Distribution Detection]], [[Overconfidence and OOD Behavior]].
