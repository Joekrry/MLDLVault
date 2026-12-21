---
tags: [learning-theory, pac, sample-complexity]
status: complete
---

# PAC Learning

## Definition
A class $\mathcal H$ is **PAC learnable** (Valiant 1984) if there is an algorithm and a function $n(\varepsilon,\delta)$ such that for every distribution (realizable setting: labels come from some $h^*\in\mathcal H$) and any $\varepsilon,\delta\in(0,1)$, given $n\ge n(\varepsilon,\delta)$ i.i.d. examples the algorithm outputs $\hat h$ with $R(\hat h)\le\varepsilon$ with probability $\ge1-\delta$. "Probably approximately correct." Efficient PAC learning also requires polynomial time ([[Computational Complexity of Learning]]).

## Finite classes
**Realizable:** ERM returns a consistent hypothesis. A fixed bad hypothesis ($R>\varepsilon$) survives $n$ examples with probability $\le(1-\varepsilon)^n\le e^{-\varepsilon n}$; union bound over $\lvert\mathcal H\rvert$: failure probability $\le\lvert\mathcal H\rvert e^{-\varepsilon n}\le\delta$ when
$$n\ge\frac1\varepsilon\Big(\ln\lvert\mathcal H\rvert+\ln\frac1\delta\Big).$$
**Agnostic** (no perfect $h^*$): by Hoeffding and union bound, with probability $\ge1-\delta$, $\sup_h\lvert R-\hat R\rvert\le\sqrt{\frac{\ln(2\lvert\mathcal H\rvert/\delta)}{2n}}$, so $R(\hat h)\le\min_hR(h)+2\sqrt{\cdot}$; sample complexity $O\big(\frac{\ln\lvert\mathcal H\rvert+\ln(1/\delta)}{\varepsilon^2}\big)$. Realizable rates are $1/\varepsilon$; agnostic $1/\varepsilon^2$.

## Infinite classes
$\ln\lvert\mathcal H\rvert$ is replaced by a capacity measure: VC dimension $d$ gives $n=\Theta\big(\frac{d+\ln(1/\delta)}{\varepsilon}\big)$ (realizable) or $\Theta\big(\frac{d+\ln(1/\delta)}{\varepsilon^2}\big)$ (agnostic) ([[VC Dimension]]). Fundamental theorem: finite VC dimension iff PAC learnable (binary classification).

## Meaning and limits
Worst-case over distributions, hence pessimistic; bounds with parameter-count-like $d$ are vacuous for large networks ([[PAC-Bayes Bounds]], [[Margin Theory]] give sharper alternatives).

## Links
Related: [[Uniform Convergence and Generalization Bounds]], [[Concentration Inequalities]].
