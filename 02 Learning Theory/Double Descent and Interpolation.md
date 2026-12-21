---
tags: [learning-theory, double-descent, overparameterization]
status: complete
---

# Double Descent and Interpolation

## Phenomenon
Classical theory predicts a U-shaped test error against capacity. Belkin et al. (2019) observed that for models able to interpolate (reach zero training error), test error rises to a peak near the **interpolation threshold** (capacity $\approx$ number of training points) and then decreases again as capacity grows further: **double descent**.

## Forms
- **Model-wise:** vary width/parameters ($p$) at fixed $n$; peak near $p\approx n$.
- **Epoch-wise:** at fixed model, test error falls, rises, then falls again with more training.
- **Sample-wise:** more data can hurt near the threshold (Nakkiran et al. 2020/2021).
Peaks are strongest with label noise and weak regularization; optimal regularization can remove them.

## Mechanism in linear regression
Minimum-norm least squares $\hat\beta=X^+y$ with $p$ features and $n$ samples: near $p=n$ the smallest singular value of $X$ approaches 0, so $\lVert\hat\beta\rVert$ and variance blow up ([[Singular Value Decomposition]], [[Random Matrices]]); for $p\gg n$ the min-norm solution spreads weight over many directions and variance falls, with implicit regularization from choosing the smallest-norm interpolant ([[Implicit Regularization]]). Asymptotic risk curves can be derived exactly (Hastie et al. 2022) for proportional $p/n$.

## Implications
Training error zero does not imply poor generalization; capacity measured by parameter count is not monotone predictor of test error; "bigger is better" can hold beyond the threshold ([[Benign Overfitting]], [[Overparameterization and Lottery Ticket]]). Practical advice: avoid sitting at $p\approx n$ with noisy labels; regularize or scale up.

## Caveats
Visibility depends on optimizer, noise, and definition of effective capacity; not all architectures or datasets show pronounced peaks; epoch-wise double descent resembles different features learned at different time scales.

## Links
Related: [[Bias-Variance Tradeoff]], [[Learning Curves]], [[Overfitting Playbook]].
