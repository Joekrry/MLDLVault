---
tags: [learning-theory, optimization, implicit-bias]
status: complete
---

# Implicit Regularization

Even without explicit penalties, the optimization algorithm prefers certain solutions among the many that fit the data.

## Gradient descent on least squares
Initialized at zero, GD on an underdetermined $\min\lVert Xw-y\rVert^2$ stays in the row space of $X$ and converges to the minimum-$\ell_2$-norm interpolant $X^+y$. Early stopping acts like ridge ([[Early Stopping]], [[Regularization as MAP Estimation]]).

## Max-margin bias on separable data
Soudry et al. (2018): for logistic (or exponential) loss on linearly separable data, GD drives $\lVert w\rVert\to\infty$ while its direction converges to the **hard-margin SVM** solution, slowly (rate $\sim1/\ln t$). So cross-entropy training keeps increasing margin after zero training error ([[Margin Theory]]). Other optimizers imply other biases: mirror descent and coordinate descent give $\ell_1$-type biases; Adam differs from SGD.

## Matrix factorization and low-rank bias
GD from small initialization on $\min\lVert\mathcal A(UV^\top)-y\rVert^2$ tends toward low-rank / minimum nuclear norm solutions (Gunasekar et al. 2017; Arora et al. 2019 for deep linear networks); the conjecture of exact nuclear-norm minimization was later challenged (Razin and Cohen 2020), with rank minimization as a more accurate view in some settings. Initialization scale controls the regime ([[Neural Tangent Kernel and Lazy Training]]).

## SGD noise and flatness
Stochasticity biases toward flatter, lower-curvature solutions and acts like an effective regularizer depending on learning-rate/batch ratio ([[Flat versus Sharp Minima]], [[Edge of Stability]]).

## Pitfalls
Results are for idealized settings (linear models, small init, infinite time, continuous time); real training has finite steps, normalization, adaptive optimizers. Implicit bias is one ingredient of generalization ([[Benign Overfitting]]), not a full explanation.

## Links
Related: [[Stochastic Gradient Descent]], [[Inductive Bias and Occam Razor]].
