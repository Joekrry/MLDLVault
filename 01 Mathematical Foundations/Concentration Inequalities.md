---
tags: [probability, concentration, theory]
status: complete
---

# Concentration Inequalities

They bound how far a random variable strays from its mean, non-asymptotically; they are the engine of generalization bounds ([[PAC Learning]]).

## Basic bounds
- **Markov:** for $X\ge0$, $P(X\ge t)\le\mathbb E X/t$.
- **Chebyshev:** $P(\lvert X-\mu\rvert\ge t)\le\sigma^2/t^2$ (Markov applied to $(X-\mu)^2$).
- **Chernoff method:** $P(X\ge t)\le\min_{s>0}e^{-st}\mathbb E[e^{sX}]$ (Markov on $e^{sX}$), giving exponential tails.

## Hoeffding
For independent $X_i\in[a_i,b_i]$ and $S=\sum X_i$:
$$P(S-\mathbb ES\ge t)\le\exp\!\Big(-\frac{2t^2}{\sum(b_i-a_i)^2}\Big).$$
For the mean of $n$ i.i.d. variables in $[0,1]$: $P(\lvert\bar X-\mu\rvert\ge\varepsilon)\le2e^{-2n\varepsilon^2}$. So $n\ge\frac{\ln(2/\delta)}{2\varepsilon^2}$ samples give error $\le\varepsilon$ with probability $1-\delta$ (used to bound test-set error, [[Confidence Intervals for Metrics]]).

## Variants
**Bernstein:** uses variance, giving tighter bounds when variance is small: tail $\exp(-\frac{t^2/2}{\sigma^2+bt/3})$ (bounded by $b$). **McDiarmid:** for $f$ with bounded differences $c_i$ when changing the $i$-th input, $P(f-\mathbb Ef\ge t)\le\exp(-2t^2/\sum c_i^2)$, used for stability and Rademacher bounds. Sub-Gaussian and sub-exponential variables are characterized by such tails.

## Pitfalls
Bounds can be loose by large constants; they require independence (or bounded dependence) and boundedness or tail assumptions. Union bounds across many hypotheses introduce $\ln(\text{count})$ terms ([[Probability Axioms and Conditioning]]); adaptively selected hypotheses violate independence ([[Benchmark Design and Test Set Reuse]]).

## Links
Related: [[Law of Large Numbers and CLT]], [[Monte Carlo Estimation]].
