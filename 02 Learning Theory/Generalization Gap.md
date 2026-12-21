---
tags: [learning-theory, generalization]
status: complete
---

# Generalization Gap

## Definition
For a learned $\hat h$: $\text{gap}=R(\hat h)-\hat R_S(\hat h)$, the difference between true and training risk. Because $\hat h$ depends on $S$, $\hat R_S(\hat h)$ is a biased (optimistic) estimate of $R(\hat h)$: $\mathbb E[\hat R_S(\hat h)]\le\mathbb E[R(\hat h)]$ for ERM-like procedures.

## Estimation
Use independent held-out data: for a fixed $\hat h$ and $m$ test points, $\hat R_{\text{test}}$ is an unbiased estimate, with Hoeffding deviation $\sqrt{\ln(2/\delta)/(2m)}$ for losses in $[0,1]$ ([[Concentration Inequalities]], [[Confidence Intervals for Metrics]]). Cross-validation estimates the gap without a dedicated test set ([[Cross-Validation]]).

## What controls it
Theory: capacity of $\mathcal H$ (VC dimension, Rademacher complexity), algorithmic stability, PAC-Bayes complexity, margin ([[Uniform Convergence and Generalization Bounds]], [[Stability and Generalization]], [[PAC-Bayes Bounds]]). Typically gap $\propto\sqrt{\text{complexity}/n}$ in worst-case bounds.
Practice: more data, regularization, early stopping, augmentation ([[Overfitting Playbook]]).

## Caveats
Classical bounds based on parameter counts are vacuous for modern networks that interpolate yet generalize ([[Double Descent and Interpolation]]; Zhang et al. 2017). Empirically, a small gap is not the goal: validation risk is. A large gap with small test error is fine; a small gap with high error is underfitting ([[Train-Validation-Test Gap Interpretation]]).

## Links
Related: [[Supervised Learning Formalism]], [[Learning Curves]].
