---
tags: [architectures, memory, energy-based]
status: complete
---

# Hopfield Networks and Associative Memory

## Classical Hopfield network
Binary units $s_i\in\{\pm1\}$, symmetric weights $W$ with zero diagonal, **energy** $E(s)=-\tfrac12s^\top Ws$ (Hopfield 1982). Asynchronous updates $s_i\leftarrow\operatorname{sign}(\sum_jW_{ij}s_j)$ never increase $E$ (symmetric weights), so dynamics converge to local minima = stored patterns (attractors): content-addressable memory that completes noisy cues. Hebbian storage of patterns $\xi^\mu$: $W=\frac1N\sum_\mu\xi^\mu\xi^{\mu\top}$.

## Capacity
Random patterns can be stored with retrieval up to about $0.14N$ patterns for $N$ neurons (Amit, Gutfreund, Sompolinsky); beyond that, spurious states and catastrophic failure. Spurious attractors: mixtures and reversed patterns.

## Modern Hopfield networks
Krotov and Hopfield (2016) use higher-order energy $E=-\sum_\mu F(\xi^{\mu\top}s)$; Ramsauer et al. (2021) with continuous states: $E(x)=-\operatorname{lse}(\beta,\Xi^\top x)+\tfrac12x^\top x+\text{const}$ and update $x\leftarrow\Xi\,\operatorname{softmax}(\beta\Xi^\top x)$. Capacity grows **exponentially** in dimension. This update is exactly the **attention** operation with the stored patterns as keys/values, linking transformer attention to associative memory retrieval ([[Attention Mechanism]], [[Self-Attention and Multi-Head Attention]], [[Numerical Stability Tricks]] for log-sum-exp).

## Relations
Energy-based models and Boltzmann machines add stochasticity and latent units ([[Energy-Based Models]], [[Boltzmann Machines and RBMs]]); Ising/MRF connection ([[Markov Random Fields]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Retrieves wrong/blended pattern | Overloaded memory, correlated patterns | Modern Hopfield, orthogonalize |
| Oscillation | Asynchrony not used or asymmetric weights | Symmetric $W$, async updates |
| Metastable averaging | Low $\beta$ | Increase $\beta$ |

## Links
Related: [[Memory-Augmented Networks]].
