---
tags: [information-theory, entropy]
status: complete
---

# Entropy and Cross-Entropy

## Definitions
Shannon entropy $H(p)=-\sum_xp(x)\ln p(x)$ (nats; use $\log_2$ for bits). Interpretation: expected surprise $-\ln p(x)$, and the minimum average code length (bits) for lossless coding of samples from $p$ (Shannon source coding). Bounds: $0\le H(p)\le\ln K$, with equality at a point mass and the uniform distribution respectively.
**Cross-entropy** $H(p,q)=-\sum p\ln q$: expected code length when coding $p$-samples with a code built for $q$. **Conditional entropy** $H(Y\mid X)=\mathbb E_X[H(p(\cdot\mid X))]$; chain rule $H(X,Y)=H(X)+H(Y\mid X)$ and $H(Y\mid X)\le H(Y)$.
**Differential entropy** $h(X)=-\int p\ln p$ can be negative and changes under reparameterization ([[Integration and Change of Variables]]); for a Gaussian $h=\tfrac12\ln(2\pi e\sigma^2)$.

## Key relation
$H(p,q)=H(p)+\mathrm{KL}(p\Vert q)$ ([[KL Divergence]]), so $H(p,q)\ge H(p)$ with equality iff $q=p$ (Gibbs' inequality, from Jensen, [[Convex Sets and Functions]]). Minimizing cross-entropy over $q$ is minimizing KL to $p$, and with empirical $p$ it is maximum likelihood ([[Maximum Likelihood Estimation]], [[Classification Loss Functions]]).

## ML relevance
Classification loss; perplexity $=\exp H(p,q)$ for language models (effective branching factor); entropy of predictions as uncertainty; entropy regularization in RL and clustering.

## Pitfalls
Entropy depends on the discretization or binning when estimated from continuous data; plug-in entropy estimates are biased low for small samples ([[Mutual Information]]); log base only rescales values, so state units.

## Links
Related: [[Probabilistic Scoring Rules]], [[Maximum Entropy Principle]].
