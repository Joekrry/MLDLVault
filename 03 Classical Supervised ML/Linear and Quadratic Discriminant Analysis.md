---
tags: [supervised, generative, classification]
status: complete
---

# Linear and Quadratic Discriminant Analysis

## Generative classifier
Model $p(x\mid y=k)=\mathcal N(\mu_k,\Sigma_k)$ with prior $\pi_k$; classify by Bayes' rule: $\arg\max_k\delta_k(x)$ with $\delta_k(x)=\ln\pi_k-\tfrac12\ln\lvert\Sigma_k\rvert-\tfrac12(x-\mu_k)^\top\Sigma_k^{-1}(x-\mu_k)$ ([[Multivariate Gaussian]], [[Bayes Optimal Predictor and Irreducible Error]]).
- **QDA:** separate $\Sigma_k$: quadratic boundaries; $K\cdot d(d+1)/2$ covariance parameters.
- **LDA:** shared $\Sigma$: quadratic terms cancel, leaving linear $\delta_k(x)=x^\top\Sigma^{-1}\mu_k-\tfrac12\mu_k^\top\Sigma^{-1}\mu_k+\ln\pi_k$. Parameters by MLE: class means, pooled covariance ([[Maximum Likelihood Estimation]]). Posterior is softmax of linear functions, the same form as [[Softmax Regression]], but fit by a different criterion.

## Fisher's criterion
Find direction $w$ maximizing between-class over within-class scatter $J(w)=\frac{w^\top S_Bw}{w^\top S_Ww}$; solution is the top generalized eigenvector of $S_W^{-1}S_B$ ([[Eigendecomposition]]); for two classes $w\propto S_W^{-1}(\mu_1-\mu_0)$, the same direction as LDA. LDA also gives supervised dimensionality reduction to at most $K-1$ dimensions.

## Regularization
When $d$ is large relative to $n$, $\hat\Sigma$ is singular or noisy: shrinkage LDA ($\hat\Sigma+\gamma I$ or Ledoit-Wolf), diagonal (naive Bayes-like) covariance, regularized discriminant analysis interpolating between LDA and QDA.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Singular covariance | $n\lesssim d$ | Rank | Shrinkage |
| Poor fit | Non-Gaussian classes | QQ plots | Discriminative models ([[Logistic Regression]]) |
| QDA overfits | Many covariance parameters | Validation | LDA / regularized |
| Sensitive to outliers | Gaussian MLE | Robust covariance | Robust estimates |

## Links
Related: [[Naive Bayes]], [[Principal Component Analysis]].
