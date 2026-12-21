---
tags: [optimization, generalization, sam]
status: complete
---

# Sharpness-Aware Minimization

## Objective
SAM (Foret et al. 2021) minimizes the worst-case loss in a neighborhood:
$$\min_\theta\max_{\lVert\epsilon\rVert_2\le\rho}\mathcal L(\theta+\epsilon).$$
A first-order approximation of the inner maximization gives $\hat\epsilon=\rho\,\frac{\nabla\mathcal L(\theta)}{\lVert\nabla\mathcal L(\theta)\rVert}$, and the update uses the gradient at the perturbed point:
1. Compute $g=\nabla\mathcal L(\theta)$ and set $\hat\epsilon=\rho g/\lVert g\rVert$.
2. Compute $g_{\text{SAM}}=\nabla\mathcal L(\theta+\hat\epsilon)$.
3. Update $\theta$ with $g_{\text{SAM}}$ using a base optimizer (SGD or Adam).

## Cost and variants
Two forward-backward passes per step: about $2\times$ compute. Variants: ASAM (scale-invariant), ESAM and LookSAM (cheaper by computing the ascent step less often or on subsets), and $m$-sharpness (perturbation computed on sub-batches), which often works better.

## Evidence
SAM improves test accuracy on CIFAR and ImageNet models and notably for vision transformers trained from scratch (Chen et al. 2022); it also helps under label noise. Gains are modest in many settings and depend on $\rho$ (typically 0.02 to 0.5). Whether the improvement arises from flatness itself is disputed ([[Flat versus Sharp Minima]]).

## Hyperparameters
$\rho$ (tune on a log grid), perturbation batch size, base optimizer. Interacts with weight decay and normalization.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Training loss not decreasing | $\rho$ too large | Sweep $\rho$ | Lower $\rho$ |
| No gain over baseline | Already well regularized | Equal tuning | Skip, save compute |
| BatchNorm statistics corrupted | Statistics updated at perturbed forward | Implementation | Update BN stats once per step |

## References
- Foret et al. (2021). Sharpness-aware minimization for efficiently improving generalization. ICLR.
- Chen, Hsieh and Gong (2022). When vision transformers outperform ResNets without pretraining or strong data augmentations. ICLR.

## Links
Related: [[Loss Landscape Geometry]], [[Weight Averaging]].
