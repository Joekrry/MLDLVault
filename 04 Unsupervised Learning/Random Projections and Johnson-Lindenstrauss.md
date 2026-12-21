---
tags: [unsupervised, dimensionality-reduction, randomized]
status: complete
---

# Random Projections and Johnson-Lindenstrauss

## Lemma
(Johnson and Lindenstrauss 1984.) For any $n$ points in $\mathbb R^d$ and $\varepsilon\in(0,1)$, a linear map $f:\mathbb R^d\to\mathbb R^k$ with $k\ge\frac{C\ln n}{\varepsilon^2}$ (e.g. $C\approx8$ to $24$ in constructive versions) preserves all pairwise distances up to factor $1\pm\varepsilon$: $(1-\varepsilon)\lVert x-y\rVert^2\le\lVert f(x)-f(y)\rVert^2\le(1+\varepsilon)\lVert x-y\rVert^2$. Remarkably $k$ is independent of the ambient dimension $d$.

## Construction
$f(x)=\frac1{\sqrt k}Rx$ with $R\in\mathbb R^{k\times d}$ having i.i.d. $\mathcal N(0,1)$ entries (or sparse $\pm1$/$\{0,\pm1\}$ entries, Achlioptas 2003). **Why it works:** for fixed $v$, $\lVert Rv\rVert^2/\lVert v\rVert^2/k$ is a scaled $\chi^2_k$ with mean 1 and sub-exponential concentration, $P(\lvert\cdot-1\rvert>\varepsilon)\le2e^{-k\varepsilon^2/8}$ ([[Concentration Inequalities]]); union bound over $\binom n2$ pairs gives the $\ln n$ requirement. Data-oblivious: no training; fast variants (FJLT, sparse JL) multiply in $O(d\log d)$.

## Uses
Approximate nearest-neighbor search and sketching, compressed learning, random features for kernels, speeding up regression and SVD (randomized SVD uses random range finders, [[Singular Value Decomposition]]), preserving margins ([[Margin Theory]]). Compressed sensing relies on related restricted isometry ([[Sparse Coding and Dictionary Learning]]).

## Limits
Preserves pairwise distances, not variance directions (PCA is better when a good low-dimensional linear subspace exists); $k\sim\ln n/\varepsilon^2$ can still be large for small $\varepsilon$; projected coordinates are not interpretable.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Distortion larger than expected | $k$ too small | Increase $k$ |
| Results vary across seeds | Randomness | Average/ensemble |

## Links
Related: [[Principal Component Analysis]], [[Curse of Dimensionality]].
