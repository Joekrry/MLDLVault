---
tags: [learning-theory, vc-dimension, capacity]
status: complete
---

# VC Dimension

## Shattering and definition
$\mathcal H$ **shatters** a set $\{x_1,\dots,x_m\}$ if it realizes all $2^m$ labelings. The VC dimension $d_{VC}(\mathcal H)$ is the largest $m$ for which some set of size $m$ is shattered (infinite if arbitrarily large sets are).

## Examples
- Intervals on the line: 2. Thresholds: 1.
- Halfspaces (linear classifiers with bias) in $\mathbb R^p$: $p+1$.
- Axis-aligned rectangles in $\mathbb R^2$: 4.
- $\{\operatorname{sign}\sin(\omega x)\}$: infinite (one parameter, infinite capacity).
- Neural networks with $W$ weights: $O(W\log W)$ for piecewise-linear activations, $O(W^2)$ upper bounds for sigmoid (Bartlett et al.); sharper bound $\tilde\Theta(WL\log W)$ with depth $L$.

## Growth function and Sauer-Shelah lemma
$\Pi_{\mathcal H}(m)=\max_{x_{1:m}}\lvert\{(h(x_1),\dots,h(x_m))\}\rvert\le2^m$. If $d_{VC}=d$, then
$$\Pi_{\mathcal H}(m)\le\sum_{i=0}^d\binom mi\le\Big(\frac{em}d\Big)^d\quad(m\ge d).$$
So growth is exponential up to $m=d$ and polynomial afterwards. Bound for ERM: with probability $\ge1-\delta$, $R(h)\le\hat R(h)+O\Big(\sqrt{\frac{d\ln(n/d)+\ln(1/\delta)}{n}}\Big)$ ([[Uniform Convergence and Generalization Bounds]]).

## Role
Characterizes learnability: binary classes are PAC learnable iff finite $d_{VC}$ ([[PAC Learning]]); lower bound $\Omega(d/\varepsilon)$ samples.

## Limits
Distribution-free and worst-case: ignores margin, data geometry and optimizer. Vacuous for overparameterized networks that generalize ([[Double Descent and Interpolation]]). Not parameter count: depends on structure.

## Links
Related: [[Rademacher Complexity]], [[Structural Risk Minimization]].
