---
tags: [optimization, second-order, preconditioning]
status: complete
---

# Preconditioned Optimizers

A preconditioned step is $\theta\leftarrow\theta-\eta P^{-1}g$. $P$ approximates curvature so that the transformed problem is better conditioned ([[Convergence Rates]]). Diagonal $P$ gives Adam-style methods ([[AdaGrad and RMSProp]]); richer structure captures correlations between parameters.

## K-FAC (Martens and Grosse 2015)
For a dense layer $s=Wa$, the gradient is $\nabla_W=\delta a^\top$ and the layer's Fisher block approximately factorizes (assuming independence of activations and backpropagated signals) as a Kronecker product $F\approx A\otimes G$ with $A=\mathbb E[aa^\top]$, $G=\mathbb E[\delta\delta^\top]$. Using $(A\otimes G)^{-1}=A^{-1}\otimes G^{-1}$, the update is $G^{-1}\nabla_WA^{-1}$: inversions of matrices of the layer's input and output sizes instead of their product. Cost: factor estimation and periodic inversion; damping needed.

## Shampoo (Gupta et al. 2018)
For a matrix gradient $G_t$, accumulate $L_t=\sum G_tG_t^\top$ and $R_t=\sum G_t^\top G_t$, and update $W\leftarrow W-\eta L_t^{-1/4}G_tR_t^{-1/4}$. Matrix roots are computed periodically; engineering for scale is nontrivial. Distributed Shampoo variants have won optimizer benchmarks for some workloads (AlgoPerf).

## Muon (Jordan et al. 2024)
For each 2D weight, take the momentum update and replace it by its nearest semi-orthogonal matrix (via a few Newton-Schulz iterations approximating $UV^\top$ from the SVD $U\Sigma V^\top$), equalizing singular values of the update. Used with Adam for non-matrix parameters. Reported speedups in language model training are recent and still being assessed independently; treat as promising, not settled.

## Trade-offs
More compute and memory per step and added hyperparameters (update frequency, damping) versus fewer steps. Wall-clock benefit must be measured against well-tuned AdamW ([[Adam Variants]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Instability | Inverse of near-singular factors | Eigenvalue floor | Damping |
| No wall-clock gain | Overhead of inversions | Step time vs steps | Update less often |
| Divergence in low precision | Matrix roots in fp16 | Dtype | fp32 for preconditioner |

## References
- Martens and Grosse (2015). Optimizing neural networks with Kronecker-factored approximate curvature. ICML.
- Gupta, Koren and Singer (2018). Shampoo: Preconditioned stochastic tensor optimization. ICML.
- Jordan et al. (2024). Muon: An optimizer for hidden layers in neural networks (blog/report).

## Links
Related: [[Second-Order Methods]], [[Quasi-Newton and L-BFGS]].
