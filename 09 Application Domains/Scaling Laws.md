---
tags: [nlp, scaling, language-models]
status: complete
---

# Scaling Laws

## Empirical power laws
Kaplan et al. (2020): test loss follows power laws in non-embedding parameters $N$, dataset tokens $D$, and compute $C$ when others are not bottlenecks: $L(N)\approx(N_c/N)^{\alpha_N}$, $\alpha_N\approx0.076$; $L(D)\approx(D_c/D)^{\alpha_D}$, $\alpha_D\approx0.095$; trends hold over many orders of magnitude, with weak dependence on architecture shape. Their analysis suggested favoring larger models trained on relatively fewer tokens (compute-efficient frontier: loss $\propto C_{\min}^{-0.050}$, optimal model size growing roughly as $C^{0.73}$). Later work attributes much of the disagreement with Hoffmann et al. to Kaplan's constant-length warmup and to how embedding and last-layer compute are counted (Porian et al. 2024).

## Compute-optimal training
Hoffmann et al. (2022, "Chinchilla"): fit $L(N,D)=E+\frac A{N^\alpha}+\frac B{D^\beta}$; with training compute $C\approx6ND$ FLOPs ([[Capacity and Parameter Counting]]), loss for fixed $C$ is minimized by scaling $N$ and $D$ **equally**: roughly $D\approx20N$ tokens. A 70B model trained on 1.4T tokens outperformed the 280B Gopher trained on 300B tokens at equal compute. Subsequent practice trains smaller models on far more tokens (beyond compute-optimal) because inference cost depends on $N$ (over-training for deployment); data repetition and data quality alter exponents (Muennighoff et al. 2023: repeated data up to ~4 epochs is nearly as useful as fresh).

## Uses and limits
Plan model/data/compute budgets, extrapolate from small runs (careful: small-scale fits can mislead), choose hyperparameters transfer (µP, [[Weight Initialization]], [[Learning Rate Selection]]). Caveats: loss is not downstream capability ([[Emergent Abilities and Their Critiques]]); exponents depend on data distribution and tokenization; irreducible term $E$; laws break near data limits (the "data wall") and for MoE/other architectures ([[Mixture of Experts]]); fits reported with uncertainty rarely.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Extrapolation misses | Regime change | Residuals at large scale | Fit on larger runs |
| Compute-optimal model underperforms in deployment | Inference cost ignored | Total cost | Over-train smaller model |
| Different exponents across studies | Data, LR schedule, fitting method | Methods | Compare protocols |

## Links
Related: [[Language Modeling]], [[Vision Transformers]].
