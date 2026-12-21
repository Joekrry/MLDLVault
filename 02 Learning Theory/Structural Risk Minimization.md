---
tags: [learning-theory, model-selection, capacity]
status: complete
---

# Structural Risk Minimization

## Idea
Vapnik's SRM organizes hypotheses into nested classes $\mathcal H_1\subset\mathcal H_2\subset\dots$ of increasing complexity and picks the class and hypothesis minimizing a bound on true risk: empirical risk plus a complexity penalty, $\hat R_S(h)+\text{pen}(d_k,n)$.

## Mechanism
Training error decreases with capacity while the penalty $\approx\sqrt{d_k/n}$ increases; their sum is minimized at an intermediate complexity: the theoretical picture behind the U-shaped validation curve ([[Validation Curves]], [[Bias-Variance Tradeoff]]).

## Instances
Regularized ERM $\min\hat R(h)+\lambda\Omega(h)$ with nested norm balls $\{\Omega(h)\le B_k\}$ (ridge, lasso, SVM margin), polynomial degree selection, tree pruning, early stopping as an implicit nested family ([[Early Stopping]]). Model selection criteria (AIC, BIC, MDL) are penalized-likelihood analogues ([[Minimum Description Length and Compression]]). In practice, the penalty is calibrated by validation or cross-validation instead of by the worst-case bound ([[Cross-Validation]]).

## Guarantee
Under suitable penalties, SRM is consistent and its risk approaches that of the best class in the sequence up to the penalty (oracle inequality).

## Caveats
Worst-case penalties are too conservative for use; validation-based selection is data-hungry but more accurate in practice. Modern overparameterized models that interpolate break the monotone-complexity picture ([[Double Descent and Interpolation]]).

## Links
Related: [[Inductive Bias and Occam Razor]], [[Hyperparameter Optimization]].
