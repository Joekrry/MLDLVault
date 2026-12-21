---
tags: [optimization, generalization, sharpness]
status: complete
---

# Flat versus Sharp Minima

## Hypothesis
Minima where the loss changes little under parameter perturbation ("flat") generalize better than sharp ones. Motivation: flat minima need fewer bits to specify (Hochreiter and Schmidhuber 1997). Keskar et al. (2017) reported that large-batch training reaches sharper minima with a generalization gap.

## Measures
| Measure | Definition |
|---|---|
| Top Hessian eigenvalue | $\lambda_{\max}(\nabla^2\mathcal L)$ |
| Hessian trace | $\operatorname{tr}(\nabla^2\mathcal L)$, estimable with Hutchinson's method |
| Worst-case sharpness | $\max_{\lVert\epsilon\rVert\le\rho}\mathcal L(\theta+\epsilon)-\mathcal L(\theta)$ ([[Sharpness-Aware Minimization]]) |
| Average sharpness | Expected loss increase under random Gaussian perturbation |

## Critiques
- **Reparameterization:** in ReLU networks, scaling layer $l$ by $\alpha$ and layer $l+1$ by $1/\alpha$ leaves the function unchanged but changes Hessian-based sharpness arbitrarily, so raw weight-space sharpness does not define generalization (Dinh et al. 2017). Scale-invariant or normalized measures are needed.
- **Causality unclear:** a large empirical study finds sharpness-based measures among the better predictors of the generalization gap, but not uniformly (Jiang et al. 2020); interventions that change sharpness do not always change generalization. Evidence is mixed.
- Large-batch gaps can often be closed by retuning LR and schedule ([[Large Batch Training]]).

## Practical use
SAM-type methods reduce sharpness and often improve test accuracy at about twice the compute. Treat flatness as a useful heuristic, not a law.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Sharpness differs across rescalings | Measure not invariant | Rescale test | Use invariant measure |
| Lower sharpness, no accuracy gain | Not causal here | Held-out evaluation | Do not rely on it |

## References
- Hochreiter and Schmidhuber (1997). Flat minima. Neural Computation.
- Keskar et al. (2017). On large-batch training for deep learning. ICLR.
- Dinh et al. (2017). Sharp minima can generalize for deep nets. ICML.
- Jiang et al. (2020). Fantastic generalization measures and where to find them. ICLR.

## Links
Related: [[Loss Landscape Geometry]], [[Edge of Stability]].
