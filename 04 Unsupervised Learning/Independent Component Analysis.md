---
tags: [unsupervised, dimensionality-reduction, source-separation]
status: complete
---

# Independent Component Analysis

## Model
Observed $x=As$ with mixing matrix $A$ and statistically independent non-Gaussian sources $s$; recover $s=Wx$ with $W=A^{-1}$. Classic example: cocktail-party source separation.

## Identifiability
If at most one source is Gaussian, $A$ is identifiable up to permutation and scaling of sources (Comon 1994). With Gaussian sources, any rotation gives uncorrelated, equally valid solutions (rotation-invariant), so PCA/whitening cannot separate them: **non-Gaussianity is essential**. Sign, scale and order of components are ambiguous ([[Multivariate Gaussian]]).

## Algorithm
1. **Whiten** (center, PCA, scale to identity covariance), so the remaining unmixing is an orthogonal rotation ([[Principal Component Analysis]]).
2. Find rotation maximizing non-Gaussianity of projections $w^\top z$: measured by negentropy (approximated by $\mathbb E[G(w^\top z)]$ with $G=\ln\cosh$ or $-e^{-u^2/2}$) or kurtosis, equivalently minimizing mutual information between outputs ([[Mutual Information]], [[Entropy and Cross-Entropy]]). By the CLT, mixtures are closer to Gaussian than sources ([[Law of Large Numbers and CLT]]), so maximizing non-Gaussianity unmixes. FastICA uses fixed-point iterations (Hyvärinen); also infomax (maximum likelihood with a non-Gaussian source prior, [[Maximum Likelihood Estimation]]).

## Uses
Source separation (audio, EEG/MEG artifact removal), feature extraction (edge-like filters from natural images), causal discovery with non-Gaussian noise (LiNGAM).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Components not meaningful | Sources nearly Gaussian or dependent | Check kurtosis; other methods |
| Different runs differ | Local optima, ordering | Multiple runs, stability |
| Wrong number of sources | Unknown count | Reduce dimension by PCA, validation |
| Convolutive/nonlinear mixing | Model mismatch | Convolutive or nonlinear ICA |

## Links
Related: [[Probabilistic PCA and Factor Analysis]], [[Sparse Coding and Dictionary Learning]].
