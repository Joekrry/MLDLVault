---
tags: [supervised, svm, kernels, margin]
status: complete
---

# Support Vector Machines

## Hard margin
For separable data with $y_i\in\{\pm1\}$: maximize the margin $\frac2{\lVert w\rVert}$, i.e. $\min\tfrac12\lVert w\rVert^2$ s.t. $y_i(w^\top x_i+b)\ge1$.

## Soft margin
Slack $\xi_i\ge0$: $\min\tfrac12\lVert w\rVert^2+C\sum\xi_i$ s.t. $y_i(w^\top x_i+b)\ge1-\xi_i$. Equivalent to regularized hinge loss $\sum\max(0,1-y_if(x_i))+\frac1{2C}\lVert w\rVert^2$ ([[Classification Loss Functions]], [[Surrogate Losses and Calibration]]). Large $C$: less regularization, narrower margin, risk of overfitting.

## Dual
Lagrangian ([[Constrained Optimization and Duality]]): $\max_\alpha\sum\alpha_i-\tfrac12\sum_{ij}\alpha_i\alpha_jy_iy_jk(x_i,x_j)$ s.t. $0\le\alpha_i\le C$, $\sum\alpha_iy_i=0$; $w=\sum\alpha_iy_i\phi(x_i)$. Complementary slackness: $\alpha_i=0$ for points beyond the margin; $0<\alpha_i<C$ on the margin; $\alpha_i=C$ for margin violators. **Support vectors** are points with $\alpha_i>0$; the decision function $f(x)=\sum_{i\in SV}\alpha_iy_ik(x_i,x)+b$ uses only those. The kernel trick gives nonlinear boundaries ([[Kernel Trick and Mercer Theorem]]). Solved by SMO (libsvm); linear SVMs by coordinate descent/SGD (LIBLINEAR).

## Generalization
Margin bounds depend on $\lVert w\rVert R/\gamma$, not dimension ([[Margin Theory]]); the leave-one-out error is at most the fraction of support vectors.

## Practice
Standardize features; tune $C$ and kernel width $\gamma$ on a log grid; use probability calibration (Platt scaling, [[Calibration]]) since scores are not probabilities; scale poorly beyond $\sim10^5$ samples with kernels.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| All points support vectors | $C$ small or $\gamma$ large | SV fraction | Tune |
| Training accuracy 100%, test poor | $\gamma$ too large | Validation grid | Smaller $\gamma$ |
| Slow training | Large $n$, kernel | Time | Linear SVM, approximations |
| Imbalance | Majority dominates | Class-weighted $C$ | Class weights |

## Links
Related: [[Perceptron]], [[Support Vector Regression]].
