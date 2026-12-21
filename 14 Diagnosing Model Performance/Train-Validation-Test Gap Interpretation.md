---
tags: [diagnostics, evaluation, generalization]
status: complete
---

# Train-Validation-Test Gap Interpretation

Three data splits give three errors, and each gap between them has a different cause. Read the gaps in order.

## Splits and their roles
| Split | Role | Reused? |
|---|---|---|
| Train | Fit parameters | Yes |
| Validation (dev) | Choose hyperparameters, early stopping, architecture | Many times, so it becomes optimistic |
| Test | Final unbiased estimate | Once |
| Train-dev (optional) | Held-out sample of the training distribution | Separates variance from distribution shift |

## Reading the gaps
| Gap | Typical size meaning | Main causes | Next step |
|---|---|---|---|
| Reference to train | Avoidable bias | Capacity, optimization, features | [[Underfitting Playbook]] |
| Train to train-dev | Variance | Overfitting, small data | [[Overfitting Playbook]] |
| Train-dev to validation | Distribution shift | Different source, time or population | [[Distribution Shift Detection]] |
| Validation to test | Over-tuning of validation, or shift between them | Many validation reuses, small validation set, leakage | Fresh validation data; [[Leakage Detection]] |
| Test to production | Real-world shift | Drift, training-serving skew | [[Production Degradation]] |

## Interpretation rules
- **Validation below training error** can happen legitimately: regularization active only during training (dropout, augmentation) inflates training error; or the validation set is easier. Check by evaluating the training set in eval mode.
- **Validation much better than test** points to selection bias from repeated tuning or leakage between train and validation ([[Leakage Detection]], [[Duplicate and Near-Duplicate Detection]]).
- **Uncertainty first.** With $n$ evaluation examples and error $p$, the standard error is about $\sqrt{p(1-p)/n}$; for $p=0.1$, $n=1000$ that is about 1 point. Gaps within a couple of standard errors are not interpretable.
- **Time-ordered data:** split by time, not at random; otherwise validation is optimistic ([[Time Series Forecasting Failure Modes]]).
- **Grouped data** (patients, users, sessions): keep each group in one split; see [[Train-Test Mismatch]].

## Pitfalls
- A small gap does not mean good performance; it can reflect high bias with both errors high.
- Very large gap with early stopping on validation may reflect the validation set having been used to choose the stopping point.

## Links
Related: [[Bias-Variance Diagnosis in Practice]], [[Learning Curves]], [[Model Performance Diagnosis Flowchart]].
