---
tags: [evaluation, benchmarks, generalization]
status: complete
---

# Benchmark Design and Test Set Reuse

A fixed test set is a measurement instrument that wears out as it is reused to make decisions.

## Adaptive overfitting
Each choice made after seeing test scores (which model to submit, which hyperparameters to keep) leaks information about the test set. With $m$ non-adaptive models, selection bias is roughly $O(\sqrt{\log m/n})$; adaptive analyses can do worse (Dwork et al. 2015). Empirically, Recht et al. (2019) found that new CIFAR-10 and ImageNet test sets, built to mimic the originals, lowered accuracy by roughly 3 to 15 points on CIFAR-10 and 11 to 14 points on ImageNet across models while almost exactly preserving model ranking, which suggests that distribution shift and small differences in collection matter more than adaptive overfitting of the ranking. Evidence on the size of each effect is mixed.

## Design principles
- Hold out a final test set used rarely; use validation data for development ([[Train-Validation-Test Gap Interpretation]]).
- Keep test data truly independent: deduplicate against training data and pretraining corpora ([[Duplicate and Near-Duplicate Detection]]); contamination of web-scale pretraining data is a particular risk for language models.
- Document collection, labeling protocol, rater agreement and known label errors; measured test-set label error rates of a few percent exist in popular benchmarks (Northcutt et al. 2021), which bounds the achievable score and can reorder models.
- Size the test set for the differences to be detected ([[Confidence Intervals for Metrics]]).
- Cover subgroups and conditions of deployment, not only an average ([[Subgroup Performance Gaps]]).

## Leaderboard effects
- Limit submissions, or add noise to the reported score (Blum and Hardt 2015 "Ladder" mechanism).
- Rotate or refresh private test sets; use hidden held-out tests.
- Report variance across seeds and use paired comparisons ([[Statistical Comparison of Models]]).
- Saturated benchmarks stop discriminating between methods; successors should be harder and broader.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Scores drop on a fresh sample from the same source | Test-set adaptivity, subtle shift | Replicate test set | Treat original score as optimistic |
| Surprisingly high score for a pretrained model | Train-test contamination | n-gram or embedding overlap search | Decontaminate, new private data |
| Gains vanish on another benchmark | Overfitting to benchmark quirks | Cross-benchmark evaluation | Broader suite |

## References
- Dwork et al. (2015). The reusable holdout. Science.
- Blum and Hardt (2015). The Ladder: A reliable leaderboard for machine learning competitions. ICML.
- Recht et al. (2019). Do ImageNet classifiers generalize to ImageNet? ICML.
- Northcutt, Athalye and Mueller (2021). Pervasive label errors in test sets destabilize machine learning benchmarks. NeurIPS Datasets and Benchmarks.

## Links
Related: [[Goodhart Law and Metric Gaming]], [[Leakage Detection]].
