---
tags: [diagnostics, bias-variance, underfitting]
status: complete
---

# Underfitting Playbook

Underfitting means the model cannot fit even the training data: training error is far above the achievable floor (avoidable bias is large). First confirm it is underfitting and not a bug.

## Confirm the diagnosis
- Training error is high and close to validation error; both plateau above the baseline ([[Learning Curves]], [[Establishing Baselines and Bayes Error Estimates]]).
- The model cannot overfit a tiny subset. If it cannot, treat it as a bug first: [[Training Debugging Playbook]], [[Loss Not Decreasing]].
- Quantify: avoidable bias $=\text{train error}-\text{Bayes (or human-level) error}$. See [[Bias-Variance Diagnosis in Practice]].

## Remedies, in order of cost
1. **Train longer / fix optimization.** A flat but still-falling curve is under-training, not under-capacity. Check the learning rate and schedule ([[Learning Rate Diagnosis]]) and convergence ([[Plateaus and Slow Convergence]]).
2. **Reduce regularization.** Lower weight decay, dropout or augmentation strength; these trade bias for variance ([[Regularization as MAP Estimation]]).
3. **Increase capacity.** Wider or deeper network, more trees, lower kernel bandwidth, higher-degree features. Check with a [[Validation Curves|validation curve]] over capacity.
4. **Better features or inputs.** The signal may simply not be present in the inputs (leakage-free features, longer context, higher resolution). More capacity cannot recover information the input lacks.
5. **Change the model family or architecture** to one whose inductive bias fits the problem.
6. **Check the label and loss.** Noisy labels set a floor ([[Label Noise Diagnosis]]); a mismatched loss optimizes the wrong objective.

## What does not help
More training data does not fix high bias: the training and validation curves converge to the same high error. See [[Bias-Variance Tradeoff]].

## Links
Related: [[Overfitting Playbook]], [[Model Performance Diagnosis Flowchart]].
