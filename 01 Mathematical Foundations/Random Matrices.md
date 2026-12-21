---
tags: [linear-algebra, random-matrices, spectra]
status: complete
---

# Random Matrices

## Why it matters
Weight matrices at initialization, Hessians, covariance estimates in high dimension and attention matrices are large random-like matrices; their spectra follow universal laws.

## Wigner semicircle
A symmetric $n\times n$ matrix with i.i.d. entries of mean 0 and variance $\sigma^2/n$ has eigenvalue distribution converging to the semicircle on $[-2\sigma,2\sigma]$ as $n\to\infty$.

## Marchenko-Pastur
For $X\in\mathbb R^{n\times p}$ with i.i.d. zero-mean unit-variance entries and aspect ratio $\gamma=p/n$, eigenvalues of the sample covariance $\frac1nX^\top X$ concentrate on $[(1-\sqrt\gamma)^2,(1+\sqrt\gamma)^2]$ with the Marchenko-Pastur density (plus a point mass at 0 if $\gamma>1$). Consequence: when $p$ is comparable to $n$, sample covariance eigenvalues are strongly spread even when the true covariance is the identity; the largest are overestimated and the smallest underestimated. Spiked-covariance results show a BBP phase transition: true signal eigenvalues above a threshold ($1+\sqrt\gamma$) emerge as outliers, below it are undetectable.

## Singular values of random weights
For an $m\times n$ Gaussian matrix with variance $1/n$, the singular values lie in about $[1-\sqrt{m/n},\,1+\sqrt{m/n}]$ (for $m\le n$): orthogonal initialization removes this spread ([[Weight Initialization]]). Products of many random matrices have spectra that spread, explaining exploding/vanishing gradients in deep plain networks ([[Vanishing and Exploding Gradients]]).

## Hessian spectra
Trained network Hessians show a bulk plus outliers, resembling spiked random matrices ([[Loss Landscape Geometry]]); this is an analogy, not a derived theory for real networks.

## Pitfalls
Asymptotic laws need $n\to\infty$ with fixed ratios and independence assumptions that real weights or features violate.

## Links
Related: [[Eigendecomposition]], [[Double Descent and Interpolation]].
