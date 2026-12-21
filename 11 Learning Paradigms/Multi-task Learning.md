---
tags: [paradigms, multi-task]
status: complete
---

# Multi-task Learning

## Idea
Train one model on several tasks jointly so tasks share inductive bias and data, improving generalization, efficiency and sometimes representation quality (Caruana 1997).

## Architectures
- **Hard parameter sharing:** shared trunk with task-specific heads: most common; strongly regularizes (reduces overfitting risk by roughly the number of tasks).
- **Soft sharing:** separate models with regularized parameter similarity (L2 between task weights, cross-stitch networks).
- **Mixture/routing:** task-conditioned experts or adapters ([[Mixture of Experts]], [[Parameter-Efficient Fine-Tuning]]); multi-gate mixture-of-experts (MMoE) in recommenders.
- **Prompted/instruction-style multi-task:** one language model, tasks specified in the input ([[Fine-tuning and Instruction Tuning]]).

## Optimization challenges
Total loss $\sum_t w_t\mathcal L_t$. Problems: **gradient conflict** (task gradients with negative cosine similarity cancel), **differing loss scales/learning speeds** (one task dominates), **negative transfer**.
Remedies: loss weighting by **uncertainty** (Kendall et al. 2018: $\sum\frac1{2\sigma_t^2}\mathcal L_t+\ln\sigma_t$), GradNorm (equalize gradient magnitudes), dynamic weight average; **PCGrad** (Yu et al. 2020): when $g_i\cdot g_j<0$ project $g_i$ onto the normal plane of $g_j$; CAGrad, MGDA (Pareto stationary descent, [[Constrained Optimization and Duality]]); task grouping by transferability; sampling proportional to dataset size with temperature. Critique: simple scalarization with tuned weights is competitive with specialized MTL optimizers (Xin et al. 2022).

## When it helps
Related tasks with shared structure, scarce labels for some tasks, auxiliary tasks as regularizers (depth+segmentation, language modeling auxiliary losses); harms when tasks conflict or are unrelated.

## Evaluation
Per-task metrics vs single-task baselines (equal compute), report average relative improvement and worst-task regression ([[When Metrics Disagree]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| One task degrades | Gradient conflict, loss dominance | Gradient cosine, loss scale | PCGrad, weighting |
| No gain vs single-task | Unrelated tasks | Pairwise transfer | Task grouping |
| Instability | Mismatched scales | Per-task loss curves | Normalize losses |

## Links
Related: [[Transfer Learning and Fine-tuning]], [[Meta-Learning]].
