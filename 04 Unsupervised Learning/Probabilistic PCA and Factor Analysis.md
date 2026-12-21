---
tags: [unsupervised, latent-variable, pca]
status: complete
---

# Probabilistic PCA and Factor Analysis

## Latent variable model
$z\sim\mathcal N(0,I_k)$, $x=Wz+\mu+\varepsilon$, $\varepsilon\sim\mathcal N(0,\Psi)$ with $W\in\mathbb R^{d\times k}$. Marginal $x\sim\mathcal N(\mu,WW^\top+\Psi)$ ([[Multivariate Gaussian]]): a low-rank-plus-diagonal covariance with $O(dk)$ parameters instead of $O(d^2)$.

## Probabilistic PCA
$\Psi=\sigma^2I$ (isotropic noise) (Tipping and Bishop 1999). Closed-form MLE: $W=U_k(\Lambda_k-\sigma^2I)^{1/2}R$ ($R$ any rotation), $\sigma^2=\frac1{d-k}\sum_{i>k}\lambda_i$ (average discarded variance). As $\sigma^2\to0$ this recovers PCA ([[Principal Component Analysis]]). Posterior $p(z\mid x)=\mathcal N(M^{-1}W^\top(x-\mu),\sigma^2M^{-1})$, $M=W^\top W+\sigma^2I$. Fit by EM, handles missing data, gives a likelihood for comparing $k$ and for mixtures of PPCA.

## Factor analysis
$\Psi$ **diagonal** with different variances per feature: factors explain the **shared** covariance while $\Psi$ captures feature-specific noise. Unlike PCA, FA is scale-equivariant (rescaling a variable rescales its loading). No closed form; EM or MLE.

## Identifiability
$W$ is identified only up to rotation $WR$ ($WW^\top$ unchanged), so factor loadings are interpreted after a **rotation** (varimax for sparse, simple structure; oblique rotations). Number of factors by likelihood tests/BIC, parallel analysis.

## Links to deep models
The VAE with linear decoder and Gaussian noise recovers PPCA ([[Variational Autoencoders]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Heywood cases ($\psi_j\le0$) | Too many factors, small $n$ | Fewer factors, constraints |
| Uninterpretable loadings | Rotational ambiguity | Rotate, sparsity |
| Non-Gaussian latents | Model mismatch | [[Independent Component Analysis]] |

## Links
Related: [[Gaussian Mixture Models and EM]].
