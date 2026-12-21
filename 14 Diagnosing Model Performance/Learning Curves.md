---
tags: [diagnostics, evaluation, generalization]
status: complete
---

# Learning Curves

## Three kinds of curve
1. **Epoch (or step) curves**: train and validation loss/metric versus training progress.
2. **Sample-size curves**: train and validation error versus number of training examples $n$.
3. **Validation curves**: error versus a capacity or regularization setting (see [[Validation Curves]]).

## Reading epoch curves
| Pattern | Interpretation | Next step |
|---|---|---|
| Both curves still falling at the end | undertrained | train longer, raise learning rate, check schedule |
| Train falls, validation rises after a point | overfitting | early stopping at the validation minimum, regularize, more data ([[Overfitting Playbook]]) |
| Both plateau high, close together | high bias | more capacity, better features, less regularization ([[Underfitting Playbook]]) |
| Train flat at initial loss | not learning | [[Training Debugging Playbook]] |
| Validation noisy | small or high-variance validation set, or high learning rate | larger validation set, smoothing, lower LR |
| Train loss above validation loss | see below | check before trusting |

Train loss above validation loss is common and not always a bug: dropout and augmentation are active only in training; the training loss is averaged over the epoch while the model improves; the validation set may be easier. It can also signal leakage or train/eval preprocessing mismatch ([[Train-Test Mismatch]], [[Leakage Detection]]).

Test-error behavior need not be monotone: epoch-wise double descent exists (Nakkiran et al. 2019), so a transient rise does not always mean final overfitting. See [[Double Descent and Interpolation]].

## Reading sample-size curves
Train the same recipe on subsets (e.g. 10%, 20%, ..., 100% of the data), retuning regularization where it matters, over several seeds, and plot mean $\pm$ std.

| Pattern | Interpretation | Implication |
|---|---|---|
| Train and validation converge to a high error | high bias | more data will not help; change the model or features |
| Large gap that narrows as $n$ grows, validation still falling | high variance | more data, regularization, augmentation help |
| Validation flattens at a low value | near the achievable error | gains must come from elsewhere |

Extrapolation: fit $\text{err}(n)\approx a\,n^{-b}+c$ where $c$ approximates the irreducible error; empirical power-law behavior is reported across tasks (Hestness et al. 2017), but only fit within the power-law region and do not extrapolate far.

## Noise in validation estimates
For accuracy $p$ on $n_{val}$ examples the standard error is $\sqrt{p(1-p)/n_{val}}$. With $p=0.9$ and $n_{val}=1000$ this is about $0.0095$ (about 1 percentage point), so differences smaller than roughly 2 points are within noise. See [[Confidence Intervals for Metrics]].

## Pitfalls
- A single seed: curves can differ by more than the effect you are reading ([[Reproducibility and Seed Variance]]).
- Not retuning regularization and learning rate when $n$ changes.
- Comparing curves with different training budgets.
- Validation in the wrong mode (batch norm or dropout still in training mode).
- Leakage across folds when building subsets (use group-aware splits; [[Train Validation Test Splits]]).
- Smoothing that hides spikes; log raw values too.

## Links
Related: [[Bias-Variance Tradeoff]], [[Bias-Variance Diagnosis in Practice]], [[Model Performance Diagnosis Flowchart]], [[Train-Validation-Test Gap Interpretation]], [[Scaling Laws]].

## References
Hestness et al. (2017), Deep Learning Scaling is Predictable, Empirically; Nakkiran et al. (2019), Deep Double Descent.
