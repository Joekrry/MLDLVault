---
tags: [data, features, preprocessing]
status: complete
---

# Feature Scaling and Normalization

## Methods
| Method | Formula | Notes |
|---|---|---|
| Standardization (z-score) | $\frac{x-\mu}{\sigma}$ | Default for gradient-based and distance-based methods; sensitive to outliers |
| Min-max | $\frac{x-\min}{\max-\min}$ | Bounded range; outlier-sensitive |
| Robust scaling | $\frac{x-\text{median}}{\text{IQR}}$ | Outlier-resistant |
| Max-abs | $x/\max\lvert x\rvert$ | Preserves sparsity |
| Log / Box-Cox / Yeo-Johnson | Power transforms | Reduce skew; log for positive heavy tails |
| Quantile transform | Map to uniform/normal via empirical CDF | Handles arbitrary shapes; destroys distances |
| Unit-norm (row) | $x/\lVert x\rVert$ | For cosine-based and text models |

## When it matters
- **Matters:** gradient descent (conditioning: unscaled features create elongated loss surfaces; [[Convergence Rates]], [[Condition Number and Numerical Linear Algebra]]), regularized models (penalties depend on scale; [[Ridge Regression]], [[Lasso and Sparsity]]), distance/kernel methods ($k$-NN, SVM, k-means, [[k-Means and k-Means++]]), PCA ([[Principal Component Analysis]]), neural networks.
- **Does not matter:** tree-based models (invariant to monotone transformations; [[Decision Trees]]), unregularized least squares predictions (coefficient scale changes, fit does not).
- Deep networks: normalization layers reduce but do not remove the need ([[Batch Normalization]]); inputs scaled for init assumptions ([[Weight Initialization]]).

## Rules
Compute statistics on training data only and reuse at validation/test/serving ([[Data Leakage]]); store the fitted transformer with the model; scale targets for regression when losses/regularizers depend on scale; do not scale binary indicators blindly; handle outliers first or use robust scaling; per-feature versus per-sample normalization differ.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Slow/unstable optimization | Unscaled inputs | Standardize |
| Distance methods dominated by one feature | Range differences | Scale |
| Serving mismatch | Different scaling constants | Ship transformer ([[Train-Test Mismatch]]) |
| Outlier squeezes all others | Min-max with outlier | Robust scaling, clipping |

## Links
Related: [[Outliers and Robust Preprocessing]], [[Feature Engineering]].
