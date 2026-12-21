---
tags: [deep-learning, initialization]
status: complete
---

# Weight Initialization

## Intuition
Initial weights set the scale of signals and gradients at the start. Too large and activations or gradients explode; too small and they vanish. Initialization chooses a scale so that variances stay roughly constant across layers.

## Derivation: variance preservation
For a layer $z_i=\sum_{j=1}^{n_{\text{in}}}W_{ij}a_j$ with independent zero-mean weights, inputs $a_j$ of second moment $\mathbb E[a^2]$:
$$\mathrm{Var}(z_i)=n_{\text{in}}\,\mathrm{Var}(W)\,\mathbb E[a^2].$$
Forward stability requires $n_{\text{in}}\mathrm{Var}(W)\approx1$ (linear/tanh near 0); backward stability requires $n_{\text{out}}\mathrm{Var}(W)\approx1$.
- **Xavier/Glorot** (Glorot and Bengio 2010): compromise, $\mathrm{Var}(W)=\frac{2}{n_{\text{in}}+n_{\text{out}}}$; suited to tanh and linear.
- **He/Kaiming** (He et al. 2015): ReLU zeroes half of the pre-activations, so $\mathbb E[a^2]=\tfrac12\mathrm{Var}(z)$, giving $\mathrm{Var}(W)=\frac{2}{n_{\text{in}}}$.
- Biases are usually initialized to zero.

## Other schemes
| Scheme | Idea |
|---|---|
| Orthogonal (Saxe et al. 2014) | Weight matrices orthogonal; preserves norms exactly for linear nets |
| Residual-aware scaling (Fixup, zero-init last layer of a residual branch, depth-scaled init) | Keep residual stream variance from growing with depth ([[Residual Connections]]) |
| $\mu$P (Yang et al. 2022) | Parameterization in which optimal hyperparameters transfer across width |
| Pretrained | Start from learned weights ([[Transfer Learning]]) |

## Checks
- Initial loss should match the chance value ($\ln C$ for $C$ classes) ([[Initialization Diagnosis]]).
- Per-layer activation and gradient standard deviations should be roughly constant across depth ([[Activation and Gradient Monitoring]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Activations shrink with depth | Variance below preservation scale | Layer-wise std | Use He for ReLU |
| Initial loss very large | Final layer too large | Initial logits | Scale last layer small |
| Symmetric units never differentiate | All-equal init | Compare rows | Random init |
| Transformer unstable at start | Residual stream growth | Norms vs depth | Scaled residual init, warmup |

## Pitfalls
Normalization layers reduce but do not remove init sensitivity. Derivations assume independence and wide layers; they are approximations.

## References
- Glorot and Bengio (2010). Understanding the difficulty of training deep feedforward neural networks. AISTATS.
- He et al. (2015). Delving deep into rectifiers. ICCV.
- Yang et al. (2022). Tensor Programs V: Tuning large neural networks via zero-shot hyperparameter transfer. arXiv:2203.03466.

## Links
Related: [[Vanishing and Exploding Gradients]], [[Activation Functions]].
