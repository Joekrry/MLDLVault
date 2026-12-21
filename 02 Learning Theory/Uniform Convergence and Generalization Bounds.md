---
tags: [learning-theory, bounds]
status: complete
---

# Uniform Convergence and Generalization Bounds

## Uniform convergence
$\mathcal H$ has the uniform convergence property if $\sup_{h\in\mathcal H}\lvert R(h)-\hat R_S(h)\rvert\to0$ in probability at a rate independent of $\mathcal D$. It implies ERM generalizes ([[Supervised Learning Formalism]]: $R(\hat h)-R(h^*)\le2\sup\lvert R-\hat R\rvert$).

## Bounds (loss in $[0,1]$, probability $\ge1-\delta$)
| Class | Bound on $\sup_h(R-\hat R)$ |
|---|---|
| Finite | $\sqrt{\frac{\ln\lvert\mathcal H\rvert+\ln(1/\delta)}{2n}}$ (Hoeffding + union, [[PAC Learning]]) |
| VC dimension $d$ | $O\Big(\sqrt{\frac{d\ln(n/d)+\ln(1/\delta)}{n}}\Big)$ ([[VC Dimension]]) |
| Rademacher | $2\mathfrak R_n+\sqrt{\frac{\ln(1/\delta)}{2n}}$ ([[Rademacher Complexity]]) |
| Margin $\gamma$, linear, $\lVert w\rVert\le B$, $\lVert x\rVert\le R$ | $O\big(\frac{BR}{\gamma\sqrt n}\big)$ ([[Margin Theory]]) |

## Interpretation
Generalization gap $\lesssim\sqrt{\text{complexity}/n}$: $n$ must exceed capacity. These are worst-case over distributions and over all $h\in\mathcal H$, including ones the learning algorithm never returns.

## Limits for deep learning
Nagarajan and Kolter (2019) argue that uniform-convergence bounds can be vacuous even for algorithms that generalize, because the hypotheses reached by training are a data-dependent subset and bounds over the whole class must handle all of them. Numerical bounds from VC or parameter counts are far above observed gaps; norm-based, compression-based and PAC-Bayes bounds are tighter ([[PAC-Bayes Bounds]]). Bounds guide understanding (what scales with what), not model selection.

## Links
Related: [[Stability and Generalization]], [[Concentration Inequalities]], [[Generalization Gap]].
