---
tags: [probability, foundations]
status: complete
---

# Probability Axioms and Conditioning

## Axioms
A probability measure $P$ on sample space $\Omega$ with events $\mathcal F$ satisfies $P(A)\ge0$, $P(\Omega)=1$, and countable additivity for disjoint events. Consequences: $P(A^c)=1-P(A)$; $P(A\cup B)=P(A)+P(B)-P(A\cap B)$; union bound $P(\bigcup A_i)\le\sum P(A_i)$.

## Conditioning
$P(A\mid B)=\frac{P(A\cap B)}{P(B)}$ for $P(B)>0$. **Chain rule:** $P(A_1,\dots,A_n)=\prod_iP(A_i\mid A_1,\dots,A_{i-1})$, the basis of autoregressive models. **Total probability:** $P(A)=\sum_iP(A\mid B_i)P(B_i)$ for a partition $\{B_i\}$. **Bayes' rule:** $P(B\mid A)=\frac{P(A\mid B)P(B)}{P(A)}$ ([[Bayes Theorem and Conjugate Priors]]).

## Independence
$A\perp B$ iff $P(A\cap B)=P(A)P(B)$. Conditional independence $A\perp B\mid C$ iff $P(A,B\mid C)=P(A\mid C)P(B\mid C)$. Pairwise independence does not imply joint independence; independence neither implies nor is implied by conditional independence (conditioning on a common effect creates dependence: "explaining away", [[Causal Inference Basics]]).

## Example: base-rate neglect
Disease prevalence 1%, test sensitivity 95%, false positive rate 5%: $P(\text{disease}\mid+)=\frac{0.95\cdot0.01}{0.95\cdot0.01+0.05\cdot0.99}\approx0.16$. Precision depends on prevalence ([[Classification Metrics]]).

## Pitfalls
Confusing $P(A\mid B)$ with $P(B\mid A)$; conditioning on events of probability zero needs measure-theoretic care (Borel-Kolmogorov paradox); i.i.d. assumptions fail under shift ([[Distribution Shift Detection]]).

## Links
Related: [[Random Variables and Distributions]].
