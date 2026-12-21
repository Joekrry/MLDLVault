---
tags: [deep-learning, architectures, gradient-flow]
status: complete
---

# Residual Connections

## Intuition
Instead of learning a full transformation $H(x)$, a block learns a correction $F(x)$ and outputs $x+F(x)$. The identity path lets signals and gradients bypass layers, so depth does not hurt optimization the way it does in plain stacks.

## Definition and mathematics
A residual block: $x_{l+1}=x_l+F(x_l;W_l)$ (He et al. 2016). Unrolling,
$$x_L=x_l+\sum_{i=l}^{L-1}F(x_i),\qquad\frac{\partial\mathcal L}{\partial x_l}=\frac{\partial\mathcal L}{\partial x_L}\Big(I+\frac{\partial}{\partial x_l}\sum_{i=l}^{L-1}F(x_i)\Big).$$
The identity term $I$ carries the gradient directly from the output to any earlier layer, so it cannot vanish through a product of small Jacobians as in [[Vanishing and Exploding Gradients]]. Gradients can still explode if the $F$ terms are large.

## Variants and relations
- **Projection shortcut:** a $1\times1$ conv or linear map when shapes change.
- **Pre-activation blocks** (He et al. 2016b): normalization and activation before the weights, giving a cleaner identity path.
- **Highway networks:** gated skip connections.
- **DenseNet:** concatenation of earlier features.
- **Ensemble view** (Veit et al. 2016): a residual network behaves like an ensemble of many paths of different lengths; short paths carry most gradient.
- **Transformers** use residual connections around attention and MLP sublayers, with normalization placement mattering ([[Layer Norm RMSNorm Group Norm Instance Norm]]).

## Initialization
Residual-stream variance grows with depth if every branch adds variance. Common remedies: zero-initialize the last normalization scale or layer in each branch, scale branch outputs by a depth-dependent factor, or use LayerScale ([[Weight Initialization]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Activation norm grows with depth | Unscaled residual additions | Norm per block | Scaled init, Pre-LN |
| Shape mismatch errors or silent broadcast | Skip connection dimensions | Shapes | Projection shortcut ([[Tensor Shapes and Broadcasting Pitfalls]]) |
| Deep net no better than shallow | Branches near-identity/redundant | Ablate blocks | Reduce depth, [[Stochastic Depth]] |

## References
- He et al. (2016). Deep Residual Learning for Image Recognition. CVPR.
- He et al. (2016b). Identity Mappings in Deep Residual Networks. ECCV.
- Veit, Wilber and Belongie (2016). Residual Networks Behave Like Ensembles of Relatively Shallow Networks. NeurIPS.

## Links
Related: [[Multilayer Perceptrons]], [[Gradient Pathology Diagnosis]].
