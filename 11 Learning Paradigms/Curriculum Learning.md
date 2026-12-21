---
tags: [paradigms, curriculum, training]
status: complete
---

# Curriculum Learning

## Idea
Present training examples in a meaningful order, typically from **easy to hard**, as humans learn (Bengio et al. 2009). May speed convergence and improve final quality, especially for hard non-convex problems.

## Defining difficulty
Hand-crafted (sequence length, image clutter, simpler grammar, number of objects), model-based (loss of a reference model; confidence), learner-based (**self-paced learning**: include examples with current loss below a threshold that grows over time (Kumar et al. 2010)), teacher-based (a teacher selects tasks by learning progress; automatic curriculum learning in RL, [[RL Failure Modes and Debugging]]).

## Variants
- **Anti-curriculum / hard example mining:** emphasize hard examples (OHEM, focal loss; [[Classification Loss Functions]]).
- **Sampling schedules:** mixing data sources with changing weights (language model pretraining data mixes, annealing on high-quality data at the end of training) ([[Pretraining Objectives]]).
- **Length curricula** (short sequences first), resolution curricula (progressive resizing; progressive GAN), noise-level or schedule curricula for diffusion, task curricula in multi-task/RL, **warmup** as a minimal optimization curriculum ([[Learning Rate Schedules]]).

## Evidence
Benefits are task-dependent: clear in RL with sparse rewards, some algorithmic/formal-language tasks, and noisy data (where easy samples are cleaner), but modest or absent in standard supervised vision/NLP benchmarks (Wu et al. 2021: curriculum helps little under standard training budgets; random order can be as good). Gains are larger in low-budget or noisy-label regimes.

## Pitfalls
Difficulty measures may track label noise or class (biasing toward easy classes); curriculum induces distribution shift across training; extra hyperparameters (pace function); compare against a tuned random-order baseline and longer training.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Hard examples never learned | Pace too slow / easy-only bias | Per-difficulty accuracy | Mix hard examples, faster pace |
| No gain | Strong baseline | Random-order control | Drop curriculum |
| Class imbalance introduced | Difficulty correlated with class | Class histogram over time | Stratify |

## Links
Related: [[Continual Learning and Catastrophic Forgetting]], [[Active Learning]].
