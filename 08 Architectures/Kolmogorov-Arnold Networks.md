---
tags: [architectures, approximation, interpretable]
status: complete
---

# Kolmogorov-Arnold Networks

## Motivation
**Kolmogorov-Arnold representation theorem:** any continuous multivariate function on $[0,1]^n$ can be written as $f(x)=\sum_{q=0}^{2n}\Phi_q\big(\sum_{p=1}^n\phi_{q,p}(x_p)\big)$ with continuous univariate functions $\phi_{q,p},\Phi_q$. The theorem is existential; the inner functions can be highly non-smooth, which limits its direct practical use ([[Universal Approximation Theory]]).

## KAN
Liu et al. (2024) generalize this to deeper and wider networks where **edges carry learnable univariate functions** (B-splines plus a base activation) and nodes simply sum: $x^{(l+1)}_j=\sum_i\phi^{(l)}_{j,i}(x^{(l)}_i)$. There are no linear weight matrices; "weights" are spline coefficients on grids ([[Splines and GAMs]]). Grids can be refined during training (grid extension) to increase accuracy.

## Claims and evidence
- Better accuracy/parameter efficiency than MLPs on small scientific and symbolic regression tasks, and improved interpretability: functions on edges can be visualized, pruned and matched to symbolic forms.
- Faster neural scaling laws reported for smooth low-dimensional targets.
- Caveats: subsequent controlled comparisons show KAN advantages mostly on symbolic/low-dimensional regression; with matched parameters or FLOPs on vision, language and tabular tasks, MLPs are comparable or better (Yu et al. 2024); training is slower (many spline evaluations), harder to batch efficiently; continual-learning and noise robustness claims are mixed. Variants replace splines with Chebyshev/Fourier/RBF bases. Treat as a promising niche architecture for scientific function fitting, not a general replacement.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Oscillating splines/overfit | Fine grid, little data | Edge functions | Regularization, coarser grid |
| Slow training | Spline evaluation overhead | Throughput | Efficient implementations, fewer edges |
| Poor on high-dim perception | Weak inductive bias | Baseline MLP/CNN | Use appropriate architecture |

## Links
Related: [[Multilayer Perceptrons]], [[Capacity and Parameter Counting]].
