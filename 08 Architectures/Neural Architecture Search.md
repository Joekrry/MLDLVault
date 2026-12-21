---
tags: [architectures, automl, search]
status: complete
---

# Neural Architecture Search

## Components
**Search space** (what can be built): chain-structured layer choices; cell-based (search a normal and reduction cell, stack them); hierarchical/macro spaces. **Search strategy:** how to explore. **Performance estimation:** how to score candidates cheaply.

## Strategies
| Method | Idea | Cost |
|---|---|---|
| RL controller (Zoph and Le 2017; NASNet) | RNN proposes architectures, reward = validation accuracy | Thousands of GPU-days |
| Evolution (AmoebaNet) | Mutate and select with tournament | Similar |
| Random search | Strong baseline; competitive in constrained spaces (Li and Talwalkar 2019) | Low |
| Differentiable (DARTS, Liu et al. 2019) | Continuous relaxation: mixed operations $\bar o=\sum\frac{\exp\alpha_o}{\sum\exp\alpha}o(x)$; alternate gradient steps on weights and architecture parameters $\alpha$; discretize by argmax | Single GPU-days; known failure modes (collapse to parameter-free ops like skip connections) |
| Weight sharing / one-shot (ENAS, supernet) | Train one supernet; evaluate subnetworks by inheriting weights | Fast but rank-correlation with stand-alone training can be poor |
| Predictors/zero-cost proxies, hardware-aware search (MnasNet, ProxylessNAS, EfficientNet's compound search) | Surrogates of accuracy, latency in the objective | |

## Evaluation caveats
Gains depend on search space and training pipeline more than on search algorithm; benchmarks like NAS-Bench-101/201 allow cheap reproducible comparison; many NAS results shrink when baselines receive equal tuning and augmentation (Yang et al. 2020). Transferring found cells across datasets works moderately. Repeatability needs multiple seeds ([[Reproducibility and Seed Variance]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| DARTS picks only skip/identity | Optimization bias | Op histogram | Regularize, early stopping of search |
| Supernet ranking mismatch | Weight-sharing interference | Rank correlation | Better training schedule, fairness sampling |
| Gains vanish with tuning | Weak baseline | Equal budget comparison | Fair protocol |

## Links
Related: [[EfficientNet and Scaling]], [[Hyperparameter Optimization]].
