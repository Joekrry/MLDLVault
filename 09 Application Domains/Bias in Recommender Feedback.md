---
tags: [recsys, bias, causal]
status: complete
---

# Bias in Recommender Feedback

## Sources
- **Exposure/selection bias:** users only interact with items shown; missing interactions are not negatives (missing not at random).
- **Position bias:** clicks decline with rank even for equally relevant items.
- **Popularity bias:** logs dominated by popular items reinforce popularity.
- **Conformity, trust, presentation bias;** **feedback loops:** recommendations shape future data, narrowing diversity and amplifying early signals ([[Production Degradation]]).

## Position-based click model
$P(\text{click}\mid u,i,k)=\theta_k\cdot\rho_{ui}$ (examination at position $k$ times relevance). Estimating relevance $\rho$ requires estimating $\theta_k$ (result randomization/swaps, EM).

## Counterfactual methods
**Inverse propensity scoring:** weight each logged click by $1/\theta_k$ (or $1/P(\text{shown})$) for an unbiased estimate of utility under a target policy, at the price of high variance (clipping, self-normalization, doubly-robust estimators) ([[Sampling Methods]], [[Causal Inference Basics]]). Off-policy evaluation: $\hat V(\pi)=\frac1n\sum\frac{\pi(a\mid x)}{\mu(a\mid x)}r$ requires logging probabilities $\mu>0$ wherever $\pi>0$ ([[Offline versus Online Evaluation]]). Small randomized exploration slices give unbiased data for evaluation and training.

## Evaluation
Use unbiased/IPS-weighted metrics and A/B tests; standard offline top-$k$ on biased logs rewards imitating the old system. Track diversity, long-term retention and creator-exposure fairness ([[Subgroup Performance Gaps]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Recommends what was already shown | Exposure bias | Overlap with logged policy | IPS, exploration |
| IPS estimates very noisy | Small propensities | Weight distribution | Clipping, doubly robust |
| Filter bubble | Feedback loop | Diversity over time | Exploration, diversity constraints |

## Links
Related: [[Learning to Rank]], [[Cold Start and Exploration]].
