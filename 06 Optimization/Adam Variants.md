---
tags: [optimization, adaptive, optimizers]
status: complete
---

# Adam Variants

Base method: [[Adam and AdamW]]. Variants target specific weaknesses.

| Variant | Change | Motivation |
|---|---|---|
| AMSGrad (Reddi et al. 2018) | Use $\hat v_t=\max(\hat v_{t-1},v_t)$ | Fixes convex counterexamples where Adam does not converge; gains in practice are mixed |
| RAdam (Liu et al. 2020) | Rectify the adaptive term using the variance of the second-moment estimator, falling back to SGD-like steps early | Reduces need for warmup |
| AdaBelief (Zhuang et al. 2020) | Second moment of $(g_t-m_t)$ | Trust gradients that agree with their average |
| Adafactor (Shazeer and Stern 2018) | Factored second moments for matrices (row and column statistics), optional no momentum | Memory $O(n+m)$ instead of $O(nm)$ per matrix |
| LAMB (You et al. 2020) | Adam update rescaled per layer by $\lVert\theta\rVert/\lVert\text{update}\rVert$ | Large-batch training (e.g. BERT with batch 32k) |
| LARS (You et al. 2017) | Per-layer trust ratio on SGD-momentum | Large-batch CNN training |
| Lion (Chen et al. 2023) | Sign of an interpolated momentum, so every coordinate moves the same magnitude | Found by program search; less memory (one state) |
| Adam-mini, 8-bit Adam, others | Reduce optimizer-state memory | Large-model training |

## Evidence
Reported gains of newer optimizers over a well-tuned AdamW or SGD are often small once all optimizers receive equal tuning budgets (Schmidt et al. 2021; Choi et al. 2019 show that more general optimizers are never worse in principle when hyperparameters are tuned, so claimed rankings depend on the search space). Evaluate against tuned baselines with several seeds ([[Reproducibility and Seed Variance]]).

## Choosing
AdamW is the default for transformers; SGD with momentum remains competitive for CNNs; Adafactor or 8-bit variants when memory dominates; LAMB/LARS for very large batches ([[Large Batch Training]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| New optimizer underperforms paper | Different defaults, schedule, decay | Compare configs | Retune LR, $\beta$, $\epsilon$ |
| Adafactor unstable | No momentum, update scale | Loss spikes | Update clipping, momentum |
| Sign-based method diverges | LR too large for fixed-magnitude steps | LR scale (typically smaller) | Lower LR, raise decay |

## References
- Reddi, Kale and Kumar (2018). On the convergence of Adam and beyond. ICLR.
- Liu et al. (2020). On the variance of the adaptive learning rate and beyond. ICLR.
- Shazeer and Stern (2018). Adafactor. ICML.
- You et al. (2020). Large batch optimization for deep learning: training BERT in 76 minutes. ICLR.
- Chen et al. (2023). Symbolic discovery of optimization algorithms. arXiv:2302.06675.
- Choi et al. (2019). On empirical comparisons of optimizers for deep learning. arXiv:1910.05446.

## Links
Related: [[AdaGrad and RMSProp]], [[Learning Rate Schedules]].
