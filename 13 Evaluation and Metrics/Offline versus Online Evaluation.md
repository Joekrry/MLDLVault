---
tags: [evaluation, experimentation, ab-testing]
status: complete
---

# Offline versus Online Evaluation

**Offline** evaluation scores a model on logged, labeled data. **Online** evaluation measures behavior of live users under the model. Offline results are cheap and repeatable but may not predict online outcomes.

## Why they disagree
- Logged data reflect the old system's decisions (selection and exposure bias); items never shown have no labels ([[Ranking Metrics]]).
- Feedback loops: the model changes the data it later sees ([[Production Degradation]]).
- Offline metrics are proxies for the business objective ([[Goodhart Law and Metric Gaming]]).
- Latency, UI and novelty effects exist only live.

## A/B testing
Randomly assign units (users, sessions) to control or treatment and compare a pre-chosen metric.
1. Define primary metric, guardrail metrics and minimum detectable effect.
2. Size the experiment. For a two-sample test of means with common standard deviation $\sigma$: $n\approx\frac{2(z_{1-\alpha/2}+z_{1-\beta})^2\sigma^2}{\delta^2}$ per arm.
3. Randomize at the unit of independence; check sample-ratio mismatch.
4. Run for a full cycle (e.g. whole weeks) and do not stop on first significance; peeking inflates false positives unless sequential methods are used.
5. Analyze with an interval for the effect ([[Confidence Intervals for Metrics]]); correct for multiple metrics.

## Variants
- **Interleaving:** mix results from two rankers in one list and credit clicks; more sensitive than A/B for ranking comparisons, but measures preference rather than absolute metrics.
- **Counterfactual (off-policy) evaluation:** estimate a new policy's value from logged data via importance weighting, $\hat V=\frac1n\sum_i\frac{\pi(a_i\mid x_i)}{\mu(a_i\mid x_i)}r_i$; unbiased if logging probabilities $\mu$ are known and positive wherever $\pi$ is, but high variance. See [[Offline Reinforcement Learning]].
- **Shadow mode:** run the model without acting on it to compare predictions safely.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Sample-ratio mismatch | Assignment or logging bug | Chi-square on arm counts | Fix before reading results |
| Interference between units | Shared resources, social effects | Cluster randomization | Randomize by cluster |
| Win offline, flat online | Proxy misaligned, logged-data bias | Correlate past offline and online outcomes | [[Metric Selection and Business Alignment]] |

## Links
Related: [[Statistical Comparison of Models]], [[Distribution Shift Detection]].
