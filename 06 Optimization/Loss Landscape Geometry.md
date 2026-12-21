---
tags: [optimization, landscape, hessian]
status: complete
---

# Loss Landscape Geometry

## Critical points
At a critical point $\nabla f=0$, the Hessian's eigenvalues classify it: all positive means a local minimum; mixed signs a saddle; all negative a maximum. In high dimensions saddles are far more common than local maxima, and Dauphin et al. (2014) argue that saddles, rather than poor local minima, are a main obstacle. Strict saddles are escaped by noisy gradient methods (Ge et al. 2015).

## Hessian spectrum in practice
Empirical Hessians of trained networks show a bulk of eigenvalues near zero plus a few large outliers, about as many as the number of classes (Sagun et al. 2017; Ghorbani et al. 2019). Implication: the landscape is highly degenerate and ill-conditioned, with a few steep directions limiting the learning rate ([[Edge of Stability]]) and many flat ones.

## Connectivity
Independently trained solutions are often connected by low-loss paths (Garipov et al. 2018; Draxler et al. 2018). Linear mode connectivity holds between solutions that share part of their training trajectory (Frankle et al. 2020) and, after permutation alignment, sometimes between independent runs (Entezari et al. 2022). This underpins weight averaging ([[Weight Averaging]]).

## Visualization and caveats
2D loss slices with filter-normalized directions (Li et al. 2018) show smoothness differences from skip connections and width. Slices are projections of a huge space and can mislead about local geometry; scale invariances (rescaling weights across layers) change the picture without changing the function.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Plateau | Saddle or flat region | Hessian-vector power iteration for extreme eigenvalues | Noise, momentum ([[Plateaus and Slow Convergence]]) |
| Sharp loss spikes | Large top eigenvalue | $\lambda_{\max}$ versus $2/\eta$ | Lower LR |

## Pitfalls
Sharpness is not invariant to reparameterization ([[Flat versus Sharp Minima]]).

## References
- Dauphin et al. (2014). Identifying and attacking the saddle point problem in high-dimensional non-convex optimization. NeurIPS.
- Sagun et al. (2017). Empirical analysis of the Hessian of over-parametrized neural networks. arXiv:1706.04454.
- Garipov et al. (2018). Loss surfaces, mode connectivity, and fast ensembling of DNNs. NeurIPS.
- Li et al. (2018). Visualizing the loss landscape of neural nets. NeurIPS.

## Links
Related: [[Second-Order Methods]], [[Gradient Descent]].
