---
tags: [learning-theory, approximation, depth]
status: complete
---

# Universal Approximation Theory

## Classic theorems
- Cybenko (1989): one hidden layer of sigmoids is dense in $C([0,1]^d)$ in sup norm.
- Hornik, Stinchcombe and White (1989); Hornik (1991): density holds for any bounded non-constant continuous activation.
- Leshno et al. (1993): a one-hidden-layer network is dense in $C(K)$ iff the activation is non-polynomial (ReLU included).
So for any continuous $f$ on a compact set and $\varepsilon>0$ some finite-width network approximates $f$ within $\varepsilon$.

## What they do not say
No bound on the width needed (can be exponential in $d$); not that gradient descent finds the weights; not that the network generalizes. They show only that approximation error can in principle go to zero ([[Supervised Learning Formalism]]).

## Rates
Barron (1993): functions with $\int\lVert\omega\rVert\lvert\hat f(\omega)\rvert d\omega<\infty$ are approximated by width-$m$ one-hidden-layer nets with error $O(1/\sqrt m)$, dimension-free in rate but the constant depends on the Barron norm. Smooth functions in Sobolev classes need $m\sim\varepsilon^{-d/s}$ ([[Curse of Dimensionality]]).

## Depth versus width
Telgarsky (2016), Eldan and Shamir (2016): there are functions representable by depth-$k^3$ networks with polynomial width that depth-$k$ networks can only approximate with exponential width; deep ReLU nets can create exponentially many linear pieces ([[Multilayer Perceptrons]]). Depth-bounded width results (Lu et al. 2017): width $d+4$ suffices for $L^1$ universality with arbitrary depth for ReLU. Compositional functions admit efficient deep approximation without the curse (Poggio et al.).

## Beyond MLPs
Universality for CNNs, RNNs (as dynamical systems), transformers (sequence-to-sequence with positional encoding; Yun et al. 2020), operator learning.

## Links
Related: [[Mean-Field Theory of Neural Networks]], [[Capacity and Parameter Counting]].
