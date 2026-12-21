---
tags: [statistics, information, estimation]
status: complete
---

# Fisher Information and the Cramér-Rao Bound

## Definitions
Score: $s(\theta)=\nabla_\theta\ln p(x\mid\theta)$, with $\mathbb E[s]=0$ under regularity. Fisher information:
$$F(\theta)=\mathbb E[ss^\top]=-\mathbb E[\nabla^2_\theta\ln p(x\mid\theta)].$$
(The equality follows by differentiating $\int p=1$ twice.) Information adds over independent samples: $F_n=nF_1$. $F$ is the curvature of the expected log-likelihood and the local metric of KL divergence: $\mathrm{KL}(p_\theta\Vert p_{\theta+d})\approx\tfrac12d^\top Fd$ ([[KL Divergence]]).

## Cramér-Rao bound
For an unbiased estimator $\hat\theta$: $\operatorname{Cov}(\hat\theta)\succeq F(\theta)^{-1}$ (matrix order; scalar: $\operatorname{Var}\hat\theta\ge1/F$). Proof: Cauchy-Schwarz applied to $\operatorname{Cov}(\hat\theta,s)=1$. Biased estimators: $\operatorname{Var}\ge(1+b')^2/F$. The MLE is asymptotically efficient: $\sqrt n(\hat\theta-\theta)\Rightarrow\mathcal N(0,F_1^{-1})$ ([[Maximum Likelihood Estimation]]).

## Example
Bernoulli($p$): $F=\frac1{p(1-p)}$, so $\operatorname{Var}\hat p\ge\frac{p(1-p)}n$, attained by the sample mean.

## In deep learning
Natural gradient uses $F^{-1}$ ([[Second-Order Methods]], [[Preconditioned Optimizers]]); the empirical Fisher (using observed labels) differs from the true Fisher (sampling labels from the model) and the two are often conflated. Fisher is used in elastic weight consolidation (continual learning) and parameter importance.

## Pitfalls
Singular $F$ (over-parameterized or non-identifiable models) means directions with no information; the bound requires regularity (support not depending on $\theta$).

## Links
Related: [[Exponential Family]], [[Estimators Bias and Consistency]].
