---
tags: [statistics, resampling]
status: complete
---

# Bootstrap and Resampling

## Nonparametric bootstrap
Treat the empirical distribution $\hat F_n$ as the population. Draw $B$ samples of size $n$ with replacement, compute the statistic on each, and use their spread to estimate the sampling distribution: standard error $=$ std of bootstrap statistics; percentile CI $=$ quantiles; BCa corrects bias and skew. About 63.2% of original points appear in each resample ($1-1/e$); the rest are "out-of-bag", usable for validation (bagging, random forests).

## Jackknife
Leave-one-out estimates give bias and variance estimates for smooth statistics; cheaper than bootstrap but fails for non-smooth statistics (median).

## Permutation tests
Under $H_0$ of exchangeability (e.g. group labels irrelevant), permute labels many times and compare the observed statistic to the permutation distribution: exact, assumption-light ([[Hypothesis Testing and p-values]]).

## Practical rules
Resample the independent unit (clusters, patients, queries), not rows ([[Confidence Intervals for Metrics]]); for time series use block bootstrap; for paired model comparisons resample examples jointly ([[Statistical Comparison of Models]]); $B\ge1000$ for intervals.

## Failure cases
Extremes (max), very small $n$, heavy tails with infinite variance, and non-smooth functionals can break the bootstrap; it does not capture model-selection or training variance unless the whole pipeline is rerun per resample.

## Links
Related: [[Confidence and Credible Intervals]], [[Cross-Validation]].
