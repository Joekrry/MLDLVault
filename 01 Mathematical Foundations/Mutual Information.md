---
tags: [information-theory, dependence]
status: complete
---

# Mutual Information

## Definition
$I(X;Y)=\mathrm{KL}\big(p(x,y)\Vert p(x)p(y)\big)=H(X)-H(X\mid Y)=H(X)+H(Y)-H(X,Y)\ge0$, zero iff $X\perp Y$. Symmetric, invariant to invertible reparameterizations of each variable, and captures nonlinear dependence ([[Copulas and Dependence]]). For jointly Gaussian variables $I=-\tfrac12\ln(1-\rho^2)$.

## Data-processing inequality
If $X\to Y\to Z$ is a Markov chain, $I(X;Z)\le I(X;Y)$: processing cannot create information about $X$. Consequence: layers of a network cannot increase information about the input; useful information about labels is bounded by what the input carries ([[Information Bottleneck]]).

## Estimation
Hard in high dimension. Methods: histogram/binning (biased, depends on bins), $k$-NN (Kraskov et al.), and variational lower bounds: InfoNCE $I(X;Y)\ge\ln N-\mathcal L_{\text{InfoNCE}}$ ([[Ranking and Metric Learning Losses]]), MINE (Donsker-Varadhan). Neural bounds saturate at $\ln N$ and have high variance/bias for large MI; reported estimates should be treated cautiously.

## Uses
Feature selection (MI between feature and label), representation learning objectives, dependence testing, clustering evaluation (normalized MI).

## Pitfalls
Plug-in estimates are positively biased on small samples; MI for continuous variables can be infinite (deterministic relationships); invariance means MI ignores whether a relationship is easy to decode, unlike linear probes ([[Representation Probing]]).

## Links
Related: [[KL Divergence]], [[Entropy and Cross-Entropy]].
