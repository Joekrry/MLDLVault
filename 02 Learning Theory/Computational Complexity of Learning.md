---
tags: [learning-theory, complexity, hardness]
status: complete
---

# Computational Complexity of Learning

Statistical learnability (finite VC dimension) says nothing about how much computation learning requires ([[PAC Learning]]).

## Hardness results
- **Proper learning vs improper:** learning 3-term DNF by outputting 3-term DNF is NP-hard, while improper learning (outputting 3-CNF) is easy: representation matters.
- **ERM hardness:** minimizing 0-1 loss for halfspaces in the agnostic setting is NP-hard, even to approximate within constant factors (Ben-David et al.; Guruswami and Raghavendra), motivating convex surrogates ([[Surrogate Losses and Calibration]]).
- **Cryptographic barriers:** if one-way functions exist (e.g. RSA, pseudo-random function families), then some simple classes (e.g. circuits of polynomial size, shallow neural networks of depth 2-3 over certain distributions under cryptographic assumptions) cannot be learned efficiently even though they have small VC dimension (Kearns and Valiant 1994).
- **Learning parities** with noise (LPN) is believed hard; statistical-query lower bounds show gradient-based methods need exponential samples/time for parities (Shalev-Shwartz, Shamir and Shammah 2017; Abbe and Sandon).
- **Training neural networks** is NP-hard in the worst case (Blum and Rivest 1992 for tiny nets); worst-case hardness coexists with empirical success on natural data.

## Statistical-computational gaps
Some problems (sparse PCA, planted clique, tensor PCA) have information-theoretically feasible regimes that no efficient algorithm is known to reach.

## Takeaways
Distribution assumptions (margin, smoothness, benign noise) are essential to efficient learning; worst-case hardness does not predict practice. Properness, representation and loss choice change complexity.

## Links
Related: [[Constrained Optimization and Duality]], [[Online Learning and Regret]].
