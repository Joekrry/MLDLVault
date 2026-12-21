---
tags: [optimization, hyperparameters, automl]
status: complete
---

# Hyperparameter Optimization

## Problem
Minimize validation loss $\mathcal L_{\text{val}}(\lambda)$ over hyperparameters $\lambda$ (learning rate, regularization, architecture). Evaluations are expensive, noisy and generally non-differentiable.

## Methods
| Method | Idea | Notes |
|---|---|---|
| Grid search | Cartesian product | Exponential in dimension; wastes budget on unimportant parameters |
| Random search | Sample from priors | Beats grid when few hyperparameters matter (Bergstra and Bengio 2012) |
| Bayesian optimization | Surrogate (GP, TPE, random forest) plus acquisition (expected improvement, UCB) | Sample-efficient in low dimensions; struggles in high dimensions and with categorical choices |
| Successive halving / Hyperband | Run many configs briefly, keep the best fraction, give them more budget (Li et al. 2018) | Assumes early performance predicts final |
| BOHB | Hyperband with Bayesian proposals | Combines both |
| Population-based training | Parallel workers copy and perturb the best configs during training (Jaderberg et al. 2017) | Yields schedules, not fixed values |
| Hypergradients | Differentiate through training | Memory heavy, limited use |

## Practices
- Search scale parameters on log scales; set priors from experience.
- Start with the most sensitive parameters (LR); check the optimum is interior ([[Validation Curves]]).
- Use only the validation set; keep the test set clean ([[Train-Validation-Test Gap Interpretation]]); use nested CV for honest estimates ([[Cross-Validation]]).
- Account for seed noise before concluding configs differ ([[Reproducibility and Seed Variance]]).
- Control cost with early stopping rules and small proxy models, and $\mu$P-style transfer to avoid re-tuning large models ([[Weight Initialization]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Best config at range edge | Search space too narrow | Edge hits | Widen |
| Winner fails to replicate | Selection on noise | Rerun with new seeds | Replicate, expect shrinkage |
| Hyperband drops late bloomers | Early performance misleading | Rank correlation early vs final | Larger minimum budget |

## References
- Bergstra and Bengio (2012). Random search for hyper-parameter optimization. JMLR.
- Li et al. (2018). Hyperband: a novel bandit-based approach to hyperparameter optimization. JMLR.
- Jaderberg et al. (2017). Population based training of neural networks. arXiv:1711.09846.

## Links
Related: [[Hyperparameter Sensitivity Analysis]], [[Learning Rate Selection]].
