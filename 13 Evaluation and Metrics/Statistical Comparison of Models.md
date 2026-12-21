---
tags: [evaluation, statistics, hypothesis-testing]
status: complete
---

# Statistical Comparison of Models

Question: is the observed difference between two models larger than chance? Choose the test by what varies: the test examples, the training sets, or both.

## Tests
| Setting | Test | Notes |
|---|---|---|
| Two classifiers, one test set, binary correctness | **McNemar** | Uses only discordant counts $b$ (A right, B wrong) and $c$ (A wrong, B right): $\chi^2=\frac{(\lvert b-c\rvert-1)^2}{b+c}$, 1 d.o.f.; exact binomial for small $b+c$. Accounts for test-set variance, not training variance |
| Per-example or per-query score differences | Paired $t$-test or **Wilcoxon signed-rank** | Wilcoxon needs fewer distributional assumptions; both assume independent differences |
| Scores from repeated CV or resampled splits | **Corrected resampled $t$-test** (Nadeau and Bengio 2003) | Inflates variance by $\frac1J+\frac{n_{\text{test}}}{n_{\text{train}}}$ to account for overlapping training sets: $t=\frac{\bar d}{\sqrt{(\frac1J+\frac{n_2}{n_1})\hat\sigma_d^2}}$ |
| Multiple models and datasets | Friedman test with post-hoc (Demsar 2006) | Compares ranks across datasets |
| Any metric | Paired bootstrap or permutation test | Flexible; resample the unit of independence |

The naive paired $t$-test on $k$-fold scores has an inflated false-positive rate because folds share training data ([[Cross-Validation]]).

## Practical guidance
- Fix the same data, splits and tuning budget for both models.
- Include training randomness: multiple seeds per model ([[Reproducibility and Seed Variance]]).
- Report effect size and an interval for the difference ([[Confidence Intervals for Metrics]]), not only a $p$-value. A tiny difference can be significant with large $n$ and still irrelevant ([[Metric Selection and Business Alignment]]).
- Correct for multiple comparisons (Bonferroni, Holm) when many models, metrics or datasets are tested.
- Test-set reuse during development undermines all of these ([[Benchmark Design and Test Set Reuse]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Significant result that does not replicate | Multiple testing, tuning on test, seed luck | Count comparisons | Preregister, correct, more seeds |
| No significance with a visible gap | Low power, small $n$ | Interval width | More data or paired design |
| Test disagrees with intuition | Wrong test for dependence structure | Identify what varies | Choose per table above |

## References
- Dietterich (1998). Approximate statistical tests for comparing supervised classification learning algorithms. Neural Computation.
- Nadeau and Bengio (2003). Inference for the generalization error. Machine Learning.
- Demsar (2006). Statistical comparisons of classifiers over multiple data sets. JMLR.

## Links
Related: [[Ablation Studies]], [[When Metrics Disagree]].
