---
tags: [nlp, scaling, evaluation]
status: complete
---

# Emergent Abilities and Their Critiques

## Claim
Wei et al. (2022): some abilities (multi-step arithmetic, chain-of-thought reasoning, instruction following) are "emergent": near-random performance in smaller models, then abrupt improvement beyond a scale threshold, unpredictable by extrapolating smaller models ([[Scaling Laws]], [[Chain-of-Thought and Reasoning Models]]).

## Critique: metric artifacts
Schaeffer et al. (2023, "Are emergent abilities a mirage?"): sharp transitions largely vanish when using continuous or linear metrics instead of discontinuous ones. Example: exact-match accuracy on a task requiring $L$ correct tokens scales like $p^L$ when per-token accuracy $p$ improves smoothly, producing an apparent threshold; switching to token-edit distance or log-likelihood gives smooth curves ([[Classification Metrics]]). Small test sets and few points on the scale axis also create apparent jumps; sample sizes limit resolution ([[Confidence Intervals for Metrics]]).

## Current view
Smooth improvements in loss can yield threshold-like behavior in particular task metrics; this is real for *task success* even if the underlying competence grows smoothly. Some capabilities (e.g. in-context learning, induction heads) show training-time phase transitions in mechanistic studies, distinct from metric artifacts. Prediction of capability from loss remains imperfect ([[Goodhart Law and Metric Gaming]]).

## Practical implications
Evaluate with multiple metrics (including continuous ones) and fine-grained scale sweeps; do not assume abrupt thresholds are fundamental; capability forecasting needs task-specific scaling studies ([[LLM Evaluation]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| "Emergence" disappears with other metric | Nonlinear metric | Replot with continuous score | Report both |
| Apparent threshold from few model sizes | Sparse sampling | Add intermediate scales | Denser sweep |

## Links
Related: [[Prompting and In-Context Learning]], [[Benchmark Design and Test Set Reuse]].
