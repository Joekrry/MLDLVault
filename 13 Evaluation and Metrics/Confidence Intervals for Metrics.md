---
tags: [evaluation, statistics, uncertainty]
status: complete
---

# Confidence Intervals for Metrics

A point estimate of a metric from $n$ test examples has sampling error. Report an interval.

## Analytic intervals
For accuracy $\hat p$ on $n$ independent examples, the Wald interval is $\hat p\pm z_{1-\alpha/2}\sqrt{\hat p(1-\hat p)/n}$ ($z=1.96$ for 95%). It is poor near 0 or 1 and for small $n$; prefer the Wilson interval:
$$\frac{\hat p+\frac{z^2}{2n}\pm z\sqrt{\frac{\hat p(1-\hat p)}{n}+\frac{z^2}{4n^2}}}{1+\frac{z^2}{n}}.$$
For AUC, use DeLong's method ([[ROC and AUC]]).

## Bootstrap
1. Resample the test set with replacement $B$ times (e.g. 1000 or more).
2. Compute the metric on each resample.
3. Percentile interval: the $\alpha/2$ and $1-\alpha/2$ quantiles of the bootstrap values. BCa corrects bias and skew.
Works for any metric (F1, AP, NDCG). Resample at the level of the independent unit: queries, patients, or groups, not rows, when examples are clustered.

## What the interval covers
- Test-set sampling variance only. It does not include training randomness (seeds, [[Reproducibility and Seed Variance]]) unless models are retrained per resample, and it does not cover distribution shift.
- Intervals for a difference between models must come from paired resampling of the same examples; non-overlapping-intervals logic is too conservative and overlapping intervals do not imply no difference ([[Statistical Comparison of Models]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Interval too narrow | Correlated examples treated as independent | Group structure | Cluster bootstrap |
| Percentile bootstrap unstable | Few positives, small $n$ | Bootstrap histogram | Larger $n$, BCa, report counts |
| Interval excludes the value on new data | Shift, test reuse | [[Benchmark Design and Test Set Reuse]] | Fresh test data |

## Rule of thumb
Standard error of an error rate $p$ is about $\sqrt{p(1-p)/n}$: at $p=0.1$, $n=1000$, about 1 percentage point.

## Links
Related: [[Classification Metrics]], [[Train-Validation-Test Gap Interpretation]].
