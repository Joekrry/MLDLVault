---
tags: [learning-theory, rademacher, capacity]
status: complete
---

# Rademacher Complexity

## Definition
With i.i.d. Rademacher signs $\sigma_i\in\{\pm1\}$ (probability ½), the empirical Rademacher complexity of a function class $\mathcal F$ on sample $S$:
$$\hat{\mathfrak R}_S(\mathcal F)=\mathbb E_\sigma\Big[\sup_{f\in\mathcal F}\frac1n\sum_{i=1}^n\sigma_if(x_i)\Big].$$
It measures how well $\mathcal F$ can fit random noise: a rich class correlates with random labels. $\mathfrak R_n(\mathcal F)=\mathbb E_S\hat{\mathfrak R}_S$.

## Generalization bound
For $\mathcal F$ with values in $[0,1]$, with probability $\ge1-\delta$ over $S$: for all $f\in\mathcal F$,
$$\mathbb E[f]\le\frac1n\sum f(x_i)+2\mathfrak R_n(\mathcal F)+\sqrt{\frac{\ln(1/\delta)}{2n}},$$
and with $\hat{\mathfrak R}_S$ in place of $\mathfrak R_n$ at the cost of a larger constant ($3\sqrt{\ln(2/\delta)/2n}$). Proof: symmetrization plus McDiarmid's inequality ([[Concentration Inequalities]]). For binary classification, $\mathfrak R(\mathcal H)=\frac12\mathfrak R(\text{loss class})$.

## Calculations
- Finite class: $\hat{\mathfrak R}\le\sqrt{2\ln\lvert\mathcal F\rvert/n}$ (Massart lemma, for outputs in $[-1,1]$).
- Linear class $\{x\mapsto w^\top x:\lVert w\rVert_2\le B\}$ with $\lVert x\rVert_2\le R$: $\hat{\mathfrak R}\le BR/\sqrt n$, independent of dimension; depends on norm, explaining norm regularization and kernel methods.
- VC class: $\mathfrak R\le O(\sqrt{d/n})$.
- **Talagrand contraction lemma:** for $L$-Lipschitz $\phi$, $\hat{\mathfrak R}(\phi\circ\mathcal F)\le L\,\hat{\mathfrak R}(\mathcal F)$, letting bounds pass through losses and activations.
- Norm-based bounds for deep networks scale with products of layer norms (Bartlett et al. 2017), tighter than parameter counts but often still loose.

## Links
Related: [[VC Dimension]], [[Uniform Convergence and Generalization Bounds]], [[Margin Theory]].
