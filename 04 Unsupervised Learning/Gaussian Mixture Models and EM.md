---
tags: [unsupervised, clustering, em, latent-variable]
status: complete
---

# Gaussian Mixture Models and EM

## Model
$p(x)=\sum_{k=1}^K\pi_k\,\mathcal N(x\mid\mu_k,\Sigma_k)$ with mixing weights $\pi_k\ge0$, $\sum\pi_k=1$. Latent assignment $z\sim\text{Cat}(\pi)$, $x\mid z=k\sim\mathcal N(\mu_k,\Sigma_k)$ ([[Multivariate Gaussian]]). Soft clustering with ellipsoidal clusters. Log-likelihood $\sum_i\ln\sum_k\pi_k\mathcal N(x_i\mid\cdot)$ has a log of a sum, so no closed form.

## EM algorithm
**E-step:** responsibilities $r_{ik}=\frac{\pi_k\mathcal N(x_i\mid\mu_k,\Sigma_k)}{\sum_j\pi_j\mathcal N(x_i\mid\mu_j,\Sigma_j)}$ (posterior $p(z=k\mid x_i)$, [[Bayes Theorem and Conjugate Priors]]).
**M-step:** with $N_k=\sum_ir_{ik}$: $\pi_k=N_k/n$, $\mu_k=\frac1{N_k}\sum r_{ik}x_i$, $\Sigma_k=\frac1{N_k}\sum r_{ik}(x_i-\mu_k)(x_i-\mu_k)^\top$ (weighted MLE, [[Maximum Likelihood Estimation]]).
**Why it works:** the ELBO $\mathcal F(q,\theta)=\mathbb E_q[\ln p(x,z\mid\theta)]+H(q)\le\ln p(x\mid\theta)$ with equality when $q=p(z\mid x,\theta)$ (the E-step); the M-step maximizes $\mathcal F$ over $\theta$. Each iteration does not decrease the likelihood ([[KL Divergence]], [[Variational Inference]]); convergence to a local maximum or saddle.

## Pitfalls
- **Singularities:** a component collapsing on one point ($\Sigma_k\to0$) sends likelihood to infinity; regularize ($\Sigma_k+\epsilon I$), use priors (MAP), or constrain covariances.
- **Local optima, label switching;** initialize with k-means.
- **Choice of $K$:** BIC/AIC ([[Choosing the Number of Clusters]]); likelihood always increases with $K$.
- Covariance structure (full, diagonal, tied, spherical) trades parameters for flexibility; $O(Kd^2)$ parameters.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Likelihood spikes, NaN | Singular covariance | Min eigenvalue | Regularize |
| Components overlap/redundant | $K$ too large | BIC | Fewer components |
| Poor with non-Gaussian clusters | Misspecification | Residuals | Other models |

## Links
Related: [[k-Means and k-Means++]], [[Probabilistic PCA and Factor Analysis]].
