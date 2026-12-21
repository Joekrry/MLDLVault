---
tags: [evaluation, baselines, human-performance]
status: complete
---

# Baselines and Human-Level Performance

A score is only interpretable against reference points. The diagnostic use (estimating Bayes error and avoidable bias) is in [[Establishing Baselines and Bayes Error Estimates]]; this note covers how to choose and report references in evaluation.

## Reference points
| Reference | Question it answers |
|---|---|
| Trivial (prior, mean, last value) | Does the model learn anything? |
| Simple strong baseline (linear, boosted trees, kNN) | Is complexity justified? |
| Previous or incumbent system | Is it an improvement in practice? |
| Human performance | How close to expert level? |
| Oracle or upper bound | How much headroom remains? |

## Choosing human-level
- Specify who: layperson, trained annotator, domain expert, expert consensus. Reported "human accuracy" varies widely with this choice.
- Measure under the same conditions as the model (same inputs, time, instructions) and report the number of raters and agreement, for example Cohen's $\kappa=\frac{p_o-p_e}{1-p_e}$.
- Human labels are often the ground truth, so human "error" may be label noise relative to a different standard ([[Label Noise Diagnosis]]).
- Beating a human benchmark on a dataset does not imply superiority in the real task: test sets can contain annotation artifacts that models exploit ([[Spurious Correlations and Shortcut Learning]]).

## Fair baseline protocol
Same data, preprocessing, metric and a comparable tuning budget for baselines. Weak or untuned baselines inflate reported gains.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Large gain over baseline vanishes with tuning | Untuned baseline | Equal search budget | Retune baseline |
| "Superhuman" claim | Narrow benchmark, weak human protocol | Rater details | Report conditions, uncertainty |

## References
- Cohen (1960). A coefficient of agreement for nominal scales. Educational and Psychological Measurement.

## Links
Related: [[Classification Metrics]], [[Benchmark Design and Test Set Reuse]].
