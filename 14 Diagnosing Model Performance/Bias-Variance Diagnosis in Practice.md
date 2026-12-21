---
tags: [diagnostics, bias-variance]
status: complete
---

# Bias-Variance Diagnosis in Practice

The decomposition in [[Bias-Variance Tradeoff]] is defined over resampled training sets and cannot be read directly from one run. In practice the diagnosis uses error gaps as proxies.

## Error-gap decomposition
Let $e_{\text{ref}}$ be the reference error (Bayes or human-level estimate, [[Establishing Baselines and Bayes Error Estimates]]), $e_{\text{train}}$ the training error and $e_{\text{val}}$ the validation error from the same distribution as the test data. Then
$$e_{\text{val}}=\underbrace{e_{\text{ref}}}_{\text{unavoidable}}+\underbrace{(e_{\text{train}}-e_{\text{ref}})}_{\text{avoidable bias}}+\underbrace{(e_{\text{val}}-e_{\text{train}})}_{\text{variance (gap)}}.$$
This is an accounting identity; the interpretation of the last two terms as bias and variance is approximate, since training error is itself measured on the fitted sample and can be optimistic.

## Worked reading
| $e_{\text{ref}}$ | $e_{\text{train}}$ | $e_{\text{val}}$ | Diagnosis | Playbook |
|---|---|---|---|---|
| 1% | 8% | 9% | Avoidable bias 7 pts, gap 1 pt | [[Underfitting Playbook]] |
| 1% | 2% | 10% | Bias 1 pt, gap 8 pts | [[Overfitting Playbook]] |
| 1% | 8% | 16% | Both large | Fix bias first, then variance |
| 1% | 1.5% | 2% | Both small | Near the floor; look elsewhere ([[Error Analysis and Slice Discovery]]) |

If validation and test data come from different distributions than training, add a fourth term, the train-to-validation distribution gap, and measure it with a held-out slice of training data ("train-dev" set) ([[Train-Validation-Test Gap Interpretation]]).

## Empirical estimates of variance
- **Across seeds:** variance of predictions across initializations and data orders ([[Reproducibility and Seed Variance]]).
- **Across resamples:** retrain on bootstrap resamples and average per-example prediction variance. With squared loss the decomposition at test point $x$ is $\mathbb E[(\hat f(x)-y)^2]=\text{bias}^2+\text{Var}+\sigma^2$, estimable from the ensemble; for 0-1 loss, use a decomposition such as Domingos (2000).
- **Check with capacity sweeps:** raising capacity should lower bias and raise variance; see [[Validation Curves]].

## Pitfalls
- Overparameterized networks can show a non-monotone variance curve; see [[Double Descent and Interpolation]]. Variance may fall again as capacity increases past the interpolation point.
- A small validation set makes $e_{\text{val}}-e_{\text{train}}$ noisy; compute a confidence interval before acting on a gap of a point or two.
- Label noise inflates $e_{\text{train}}$ for any model; do not call it bias.

## References
- Domingos (2000). A Unified Bias-Variance Decomposition for Zero-One and Squared Loss. AAAI.

## Links
Related: [[Learning Curves]], [[Model Performance Diagnosis Flowchart]].
