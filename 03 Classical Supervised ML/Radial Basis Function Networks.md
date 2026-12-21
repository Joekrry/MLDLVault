---
tags: [supervised, kernels, neural]
status: complete
---

# Radial Basis Function Networks

## Model
$f(x)=\sum_{j=1}^Mw_j\exp\!\big(-\frac{\lVert x-c_j\rVert^2}{2\sigma_j^2}\big)+b$: a single hidden layer of localized Gaussian bumps centered at $c_j$ with width $\sigma_j$, linear output layer (Broomhead and Lowe 1988). It is a basis expansion with learned or fixed centers ([[Polynomial Regression and Basis Expansion]]).

## Training
Two-stage: (1) choose centers by $k$-means or a data subset, widths by neighbor distances (a common heuristic: $\sigma=\frac{d_{\max}}{\sqrt{2M}}$ or mean nearest-center distance); (2) solve output weights by linear least squares/ridge ([[Ridge Regression]]), a convex problem. Or train all parameters by backprop ([[Backpropagation]]).

## Relations
With a center at every training point and $\lambda$-regularization, RBF regression equals kernel ridge regression and the GP mean ([[Kernel Ridge Regression]], [[Gaussian Processes]]). Universal approximation holds for RBF nets (Park and Sandberg 1991) ([[Universal Approximation Theory]]). Localized units contrast with global ridge functions of MLPs: good interpolation near data, poor extrapolation (activations decay to 0 away from centers).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Spiky fit | Widths too small | Plot | Larger $\sigma$ |
| Overly smooth | Widths large | Residuals | Smaller $\sigma$ |
| Poor high-dimensional behavior | Curse of dimensionality | Intrinsic dimension | Reduce dimension ([[Curse of Dimensionality]]) |
| Collinear basis | Overlapping centers | Condition number | Regularize, fewer centers |

## Links
Related: [[Kernel Trick and Mercer Theorem]], [[Multilayer Perceptrons]].
