---
tags: [deep-learning, normalization, lipschitz]
status: complete
---

# Weight and Spectral Normalization

These methods reparameterize or constrain the weights rather than normalizing activations.

## Weight normalization
Write $w=g\,\frac{v}{\lVert v\rVert}$ with learned scalar $g$ and direction $v$ (Salimans and Kingma 2016). Decoupling length from direction conditions the optimization; it does not depend on batch statistics, so it suits small batches and recurrent models. The gradient with respect to $v$ is orthogonal to $v$, so $\lVert v\rVert$ grows during training.

## Spectral normalization
Divide a weight matrix by its largest singular value: $\bar W=W/\sigma(W)$, with $\sigma(W)=\max_{h\ne0}\lVert Wh\rVert_2/\lVert h\rVert_2$ (Miyato et al. 2018). Then the layer is 1-Lipschitz in the $\ell_2$ norm. With 1-Lipschitz activations (ReLU, tanh), the network's Lipschitz constant is at most the product of layer constants, i.e. $\le1$. The largest singular value is estimated cheaply by one step of power iteration per update, with the vector kept between steps.

## Uses
- GAN discriminators: Lipschitz control stabilizes training ([[GAN Training Failures]]).
- Robustness and certified bounds, invertible networks, controlled sensitivity of embeddings.
- Weight standardization (normalizing weights to zero mean, unit variance per output unit) is used with GroupNorm in some CNNs.

## Limitations
- The product bound is loose: a 1-Lipschitz network can be far from the tightest bound, and strict constraints reduce capacity and can slow training.
- Spectral norm of a convolution is not the spectral norm of the reshaped kernel matrix; implementations approximate it.
- Power iteration with few steps can underestimate $\sigma(W)$.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Discriminator too weak | Over-constrained | Compare with unconstrained | Adjust, use other regularizers |
| Estimated $\sigma$ stale | Too few power iterations | Compare to exact SVD | More iterations |
| Slow training | Constraint too tight | Gradient norms | Relax |

## References
- Salimans and Kingma (2016). Weight Normalization. NeurIPS.
- Miyato et al. (2018). Spectral Normalization for GANs. ICLR.

## Links
Related: [[Batch Normalization]], [[Layer Norm RMSNorm Group Norm Instance Norm]].
