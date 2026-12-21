---
tags: [information-theory, representation, theory]
status: complete
---

# Information Bottleneck

## Objective
Find a representation $T$ of input $X$ that is maximally compressed yet predictive of label $Y$ (Tishby, Pereira and Bialek 1999): minimize $I(X;T)-\beta I(T;Y)$ over stochastic encoders $p(t\mid x)$, with the Markov structure $Y\to X\to T$. $\beta$ trades compression against prediction. By the data-processing inequality ([[Mutual Information]]), $I(T;Y)\le I(X;Y)$.

## Variational IB
Deep VIB (Alemi et al. 2017) bounds the objective: $I(T;Y)\ge\mathbb E[\ln q(y\mid t)]+H(Y)$ (a classification loss) and $I(X;T)\le\mathbb E_x\mathrm{KL}(p(t\mid x)\Vert r(t))$ with a prior $r(t)$, giving a loss resembling a $\beta$-VAE: cross-entropy + $\beta\cdot$KL.

## The deep learning claim and critiques
Shwartz-Ziv and Tishby (2017) proposed that training has a fitting phase followed by compression of $I(X;T)$ in hidden layers. Critiques: Saxe et al. (2018) showed compression depends on the activation (observed with saturating tanh binning estimates, not with ReLU), and for deterministic networks $I(X;T)$ is infinite or constant for continuous inputs, so measured values reflect binning artifacts; compression and generalization are not shown to be causally linked. Treat IB as a useful objective (VIB regularization, robustness) rather than an established account of why deep nets generalize.

## Pitfalls
MI estimation in high dimension is unreliable ([[Mutual Information]]); choice of $\beta$ and prior matters; deterministic encoders need noise injection to make $I(X;T)$ finite.

## Links
Related: [[Minimum Description Length and Compression]], [[Variational Autoencoders]].
