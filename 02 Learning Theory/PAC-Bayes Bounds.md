---
tags: [learning-theory, pac-bayes, bayesian]
status: complete
---

# PAC-Bayes Bounds

## Setup
Fix a **prior** $P$ over hypotheses (chosen before seeing data). After seeing $S$, a **posterior** $Q$ (any distribution, e.g. a Gaussian around trained weights). The Gibbs predictor draws $h\sim Q$. Define $R(Q)=\mathbb E_{h\sim Q}R(h)$ and $\hat R_S(Q)$ likewise.

## Statement (McAllester-style, via Pinsker)
For loss in $[0,1]$, with probability $\ge1-\delta$ over $S$, simultaneously for all $Q$:
$$R(Q)\le\hat R_S(Q)+\sqrt{\frac{\mathrm{KL}(Q\Vert P)+\ln\frac{2\sqrt n}\delta}{2n}}.$$
The KL ([[KL Divergence]]) measures how far learning moved from the prior: the complexity term is data-dependent, and no union bound over a class is needed. Tighter forms use the binary KL: $\mathrm{kl}(\hat R(Q)\Vert R(Q))\le\frac{\mathrm{KL}(Q\Vert P)+\ln(2\sqrt n/\delta)}n$ (Langford-Seeger/Maurer). The square-root form above follows from this kl bound by Pinsker's inequality; it is commonly called McAllester's bound, though McAllester's original 1999 statement used a somewhat different complexity term.

## Non-vacuous bounds for deep networks
Dziugaite and Roy (2017) optimized the bound directly: choose $Q=\mathcal N(w,\operatorname{diag}(s))$ around SGD solution with a Gaussian prior, minimizing the bound over $(w,s)$, obtaining non-vacuous error bounds (16.1% on binarized MNIST, with bounds across settings in the 16 to 22% range) for networks with millions of parameters. Caveat: the task was simplified by merging the ten MNIST classes into two, and the prior was centered at the random initialization; a later critique (Pitas 2019) notes it is unclear how much each design choice contributes. Later work with compression and data-dependent priors improved bounds (Zhou et al. 2019; Pérez-Ortiz et al. 2021). The bound is a certificate for a perturbed network, not the original deterministic one.

## Intuition
Flat minima admit a wide posterior $Q$ around the solution, which keeps $\mathrm{KL}(Q\Vert P)$ small, connecting PAC-Bayes to sharpness arguments ([[Flat versus Sharp Minima]]) and to MDL ([[Minimum Description Length and Compression]]).

## Pitfalls
The prior must not depend on $S$ (except via held-out or differentially private splits); the bound for stochastic $Q$ differs from that of a deterministic predictor; numerical values depend heavily on prior choice.

## Links
Related: [[Rademacher Complexity]], [[Generalization Gap]].
