---
tags: [diagnostics, activations]
status: complete
---

# Dead ReLUs and Saturated Units

## Mechanisms
A ReLU unit is **dead** if its pre-activation is negative for (almost) all inputs: output 0 and gradient 0, so its incoming weights stop updating. Causes: large LR step pushing biases/weights negative, bad initialization or input scale, large negative bias, aggressive weight decay, or covariate shift. **Saturated** sigmoid/tanh/softmax units have $\lvert z\rvert$ large so derivative $\approx0$ (sigmoid $\le0.25$, tanh $\le1$ only near 0), producing vanishing gradients ([[Activation Functions]], [[Vanishing and Exploding Gradients]]).

## Detection
- **Fraction of zero activations** per layer over a validation batch: sustained values above ~50–90% in hidden ReLU layers (beyond expected sparsity) suggest deadness; units with exactly zero activation across the whole dataset are dead.
- Histogram of pre-activations (mean far negative; bulk below 0), and of post-activations for tanh/sigmoid (mass piled at $\pm1$ or 0/1).
- Per-unit gradient norm exactly zero; layer gradient norms collapsing.
- Count of units whose maximum activation over a large sample is $\le0$ ([[Activation and Gradient Monitoring]]).

## Remedies
Lower learning rate and add warmup; careful initialization (He, [[Weight Initialization]]); normalization layers keep pre-activations centered ([[Batch Normalization]]); Leaky ReLU/ELU/GELU/SiLU variants with nonzero negative slope; smaller bias initial values (small positive bias for ReLU is a known trick); standardize inputs; reduce weight decay or exclude biases; gradient clipping; for saturation use ReLU-family activations, appropriate loss pairing (cross-entropy with logits), input scaling.

## Notes
Some sparsity is normal and useful (20–70% zeros in ReLU nets). Transformers with GELU rarely have exactly dead units, but "dormant neurons" (low-activity units) appear in deep RL (Sokar et al. 2023) and can be reset ([[RL Failure Modes and Debugging]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Loss plateaus early, many zero activations | Dead units after large LR | Zero fraction | Lower LR, warmup, Leaky ReLU |
| Gradients vanish in sigmoid net | Saturation | Activation histogram | ReLU, normalization |
| New dead units appear mid-training | LR spike / weight decay | Track over time | Regularize, restarts |

## Links
Related: [[Gradient Pathology Diagnosis]], [[Initialization Diagnosis]].
