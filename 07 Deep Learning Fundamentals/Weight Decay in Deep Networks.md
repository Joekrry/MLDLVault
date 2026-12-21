---
tags: [deep-learning, regularization, optimization]
status: complete
---

# Weight Decay in Deep Networks

## Definitions
**L2 regularization** adds $\frac\lambda2\lVert\theta\rVert^2$ to the loss, giving gradient $g+\lambda\theta$. **Weight decay** shrinks weights directly: $\theta\leftarrow(1-\eta\lambda)\theta-\eta g$. For plain SGD the two are identical (with $\lambda_{\text{decay}}=\lambda_{\text{L2}}$). With adaptive methods they differ ([[Adam and AdamW]]): the L2 gradient is divided by $\sqrt{\hat v}$, so decay strength varies per parameter; decoupled weight decay (AdamW) applies uniform decay (Loshchilov and Hutter 2019).

## Mathematics
L2 penalty corresponds to a Gaussian prior on weights ([[Regularization as MAP Estimation]]). In SGD with momentum, decay interacts with $\eta$: the product $\eta\lambda$ sets shrinkage per step, so with decoupled decay implementations differ on whether $\lambda$ is scaled by $\eta$.

## Interaction with normalization
With BatchNorm or LayerNorm, a layer's output is invariant to the scale of its weights, so the loss does not depend on $\lVert W\rVert$ directly. Then weight decay does not constrain function capacity; it controls the effective learning rate: smaller norms give larger effective steps (angular update $\propto\eta/\lVert W\rVert^2$). Equilibrium between norm growth from gradient noise and shrinkage from decay sets a stable effective LR (van Laarhoven 2017; Hoffer et al. 2018; Li and Arora 2020). Thus decay changes optimization dynamics even in scale-invariant layers, and tuning it jointly with the learning rate matters ([[Learning Rate Diagnosis]]).

## Practical rules
- Typical values: $10^{-4}$ to $5\cdot10^{-4}$ for SGD on CNNs; 0.01 to 0.1 for AdamW on transformers.
- Exclude biases, normalization scales and often embeddings from decay.
- Sweep it on a log scale with other regularization fixed ([[Validation Curves]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Underfitting | Decay too strong | Training loss floor | Lower $\lambda$ |
| No regularization effect with Adam | Using L2 not decoupled | Optimizer docs | Use AdamW |
| Weight norms collapse | Decay without gradient signal (dead units) | Norm per layer | Check activations |
| Results change when LR changes | Coupled effective LR | Co-sweep | Tune jointly |

## References
- Loshchilov and Hutter (2019). Decoupled Weight Decay Regularization. ICLR.
- van Laarhoven (2017). L2 Regularization versus Batch and Weight Normalization. arXiv:1706.05350.
- Li and Arora (2020). An exponential learning rate schedule for deep learning. ICLR.

## Links
Related: [[Batch Normalization]], [[Overfitting Playbook]].
