---
tags: [learning-theory, margin, boosting, svm]
status: complete
---

# Margin Theory

## Margin
For a real-valued classifier $f$ and label $y\in\{\pm1\}$, the margin of example $(x,y)$ is $yf(x)$; positive means correct, large means confident. For a linear classifier $f(x)=w^\top x$, the geometric margin is $\frac{yw^\top x}{\lVert w\rVert}$.

## Margin bound
For linear classes with $\lVert w\rVert\le B$ and $\lVert x\rVert\le R$, using Rademacher complexity ($\mathfrak R\le BR/\sqrt n$) and contraction ([[Rademacher Complexity]]), with probability $\ge1-\delta$:
$$R_{0\text{-}1}(f)\le\hat R_\gamma(f)+O\Big(\frac{R B}{\gamma\sqrt n}\Big)+O\Big(\sqrt{\frac{\ln(1/\delta)}n}\Big),$$
where $\hat R_\gamma$ is the fraction of training examples with margin $<\gamma$. Generalization depends on margin relative to norm, not on dimension: justification for SVMs (maximize $\gamma$ = minimize $\lVert w\rVert$; [[Support Vector Machines]]) and for kernel methods in infinite-dimensional spaces.

## Boosting
Schapire et al. (1998): AdaBoost often continues to reduce test error after training error reaches zero because it keeps increasing the margin distribution of the voting ensemble; the bound depends on the margin and the weak learner class's complexity, not the number of rounds ([[AdaBoost]], [[Gradient Boosting]]). Later work (Breiman's counterexample, Reyzin and Schapire 2006) showed margin alone does not fully explain boosting; margin distribution and tree complexity matter.

## Deep networks
Bartlett et al. (2017) give spectrally-normalized margin bounds (output margin relative to product of spectral norms); empirically, margin distributions of normalized networks predict generalization well (Jiang et al. 2019) while remaining numerically loose. Cross-entropy training on separable data drives margins up ([[Implicit Regularization]]).

## Pitfalls
Margins are scale-dependent unless normalized by a norm; large margin does not guarantee low error if the data distribution shifts; hinge loss optimizes a margin surrogate ([[Surrogate Losses and Calibration]]).

## Links
Related: [[Uniform Convergence and Generalization Bounds]], [[Classification Loss Functions]].
