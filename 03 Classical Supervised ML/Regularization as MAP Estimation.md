---
tags: [regularization, bayesian, linear-models]
status: complete
---

# Regularization as MAP Estimation

## Core idea
Maximum a posteriori estimation maximizes $\log p(D\mid\theta)+\log p(\theta)$. The log-prior acts as a penalty added to the negative log-likelihood. See [[Maximum Likelihood Estimation]] and [[Maximum A Posteriori and Bayesian Inference]].

## Gaussian prior gives L2 (ridge)
Likelihood $y\sim\mathcal N(X\theta,\sigma^2 I)$, prior $\theta\sim\mathcal N(0,\tau^2 I)$. Then
$$-\log p(\theta\mid D) = \frac{1}{2\sigma^2}\lVert y-X\theta\rVert_2^2+\frac{1}{2\tau^2}\lVert\theta\rVert_2^2+\text{const}.$$
Multiplying by $2\sigma^2$ gives the ridge objective $\lVert y-X\theta\rVert^2+\lambda\lVert\theta\rVert^2$ with
$$\lambda=\frac{\sigma^2}{\tau^2}.$$
Stronger prior (smaller $\tau$) or noisier data (larger $\sigma$) means a larger penalty. The closed form is $\hat\theta=(X^\top X+\lambda I)^{-1}X^\top y$; here the posterior mean equals the MAP estimate.

## Laplace prior gives L1 (lasso)
Prior $p(\theta_j)=\frac1{2b}e^{-\lvert\theta_j\rvert/b}$. Then
$$-\log p(\theta\mid D)=\frac1{2\sigma^2}\lVert y-X\theta\rVert^2+\frac1b\lVert\theta\rVert_1+\text{const},$$
so the lasso objective $\lVert y-X\theta\rVert^2+\lambda\lVert\theta\rVert_1$ has $\lambda = 2\sigma^2/b$. The posterior mean is not sparse; only the MAP point is.

## Orthonormal-design solutions
If $X^\top X=I$ and $z=X^\top y$ is the OLS solution:
- Ridge: $\hat\theta_j = \dfrac{z_j}{1+\lambda}$ (uniform shrinkage, never exactly zero).
- Lasso: $\hat\theta_j=\mathrm{sign}(z_j)\max\!\big(\lvert z_j\rvert-\lambda/2,\,0\big)$ (soft-thresholding, exact zeros).

Geometric view: the L1 ball has corners on the axes, so the loss contours tend to touch it at sparse points.

## Weight decay in deep networks
For plain SGD, adding $\frac{\lambda}{2}\lVert\theta\rVert^2$ to the loss gives $\theta\leftarrow\theta-\eta(g+\lambda\theta)=(1-\eta\lambda)\theta-\eta g$: L2 penalty and weight decay coincide. With adaptive optimizers they differ; see [[Adam and AdamW]] and [[Weight Decay in Deep Networks]].

## Practical rules
- Standardize features first; the penalty depends on feature scale ([[Feature Scaling and Normalization]]).
- Do not penalize the intercept.
- Choose $\lambda$ by cross-validation along the regularization path ([[Cross-Validation]], [[Validation Curves]]).
- Correlated features: lasso tends to keep one of a group arbitrarily; [[Elastic Net]] keeps groups.
- Lasso support recovery requires conditions on the design (e.g. irrepresentable condition); do not read the selected set as causal.

## Caveats
- MAP is a point estimate and is not invariant to reparameterization of $\theta$.
- Interpreting $\lambda$ as $\sigma^2/\tau^2$ is valid only when the Gaussian-likelihood assumption holds.

## Links
Related: [[Ridge Regression]], [[Lasso and Sparsity]], [[Bias-Variance Tradeoff]], [[Minimum Description Length and Compression]].
