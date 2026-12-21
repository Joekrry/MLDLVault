---
tags: [learning-theory, stability, sgd]
status: complete
---

# Stability and Generalization

## Uniform stability
An algorithm $A$ is $\beta$-uniformly stable if replacing any single training example changes the loss at any point by at most $\beta$: $\sup_z\lvert\ell(A(S),z)-\ell(A(S^{(i)}),z)\rvert\le\beta$. Bousquet and Elisseeff (2002): stable algorithms generalize. For loss in $[0,M]$, with probability $\ge1-\delta$, $R(A(S))\le\hat R_S(A(S))+2\beta+(4n\beta+M)\sqrt{\frac{\ln(1/\delta)}{2n}}$ (a good bound needs $\beta=o(1/\sqrt n)$). In expectation, generalization gap $\le\beta$.

## Regularized ERM
For $\lambda$-strongly convex regularized objectives with $L$-Lipschitz convex loss, $\beta\le\frac{L^2}{\lambda n}$ (stability decays as $1/n$). So stronger regularization gives more stability and smaller gaps, linking regularization to generalization ([[Regularization as MAP Estimation]]). Bounds depend on the algorithm, not the whole hypothesis class, avoiding capacity measures.

## SGD
Hardt, Recht and Singer (2016): for convex, $L$-Lipschitz, $\beta_s$-smooth losses, SGD with step sizes $\eta_t\le2/\beta_s$ run for $T$ steps is stable with $\beta\le\frac{2L^2}n\sum_t\eta_t$: fewer steps and smaller learning rates mean more stability, which gives a theoretical reason for early stopping ([[Early Stopping]]). For nonconvex losses, stability bounds degrade exponentially with steps unless step sizes decay, and they are largely loose for deep networks.

## Related notions
Leave-one-out stability, differential privacy (implies stability and generalization, also under adaptive reuse: [[Benchmark Design and Test Set Reuse]]).

## Links
Related: [[Uniform Convergence and Generalization Bounds]], [[Stochastic Gradient Descent]].
