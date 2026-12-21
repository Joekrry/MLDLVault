---
tags: [diagnostics, bias-variance, overfitting, regularization]
status: complete
---

# Overfitting Playbook

Overfitting means training error is much lower than validation error because the model has fit sample-specific noise (high variance). First rule out evaluation problems that mimic it.

## Confirm the diagnosis
- Large and growing gap between training and validation error; validation error rises while training error keeps falling ([[Learning Curves]], [[Train-Validation-Test Gap Interpretation]]).
- Rule out a pipeline mismatch ([[Train-Test Mismatch]]), distribution shift ([[Distribution Shift Detection]]), and a validation set too small to be reliable (noise of order $1/\sqrt n$ in the error estimate).
- Note that a gap alone is not harmful: what matters is validation error. A model can have a large gap and still be the best available.

## Remedies, in order of cost
1. **More data**, or more effective data: augmentation, synthetic data, pretraining and transfer ([[Transfer Learning]]). Usually the most reliable fix when available.
2. **Early stopping** on validation loss; cheap and nearly always applied.
3. **Regularization:** weight decay, dropout, label smoothing, noise injection, stochastic depth. Tune one at a time with a [[Validation Curves|validation curve]]. See [[Weight Decay in Deep Networks]].
4. **Reduce capacity or complexity:** fewer parameters, shallower trees, fewer features, larger kernel bandwidth, stronger prior.
5. **Ensembling or averaging** (bagging, weight averaging) to reduce variance.
6. **Better inductive bias** (convolution, equivariance) so fewer parameters are needed.

## Pitfalls
- Tuning on the validation set repeatedly overfits it. Keep a final untouched test set.
- With modern overparameterized networks, interpolating the training set does not by itself imply poor generalization; see [[Double Descent and Interpolation]]. Judge by validation error, not by training error reaching zero.
- Regularization that is too strong turns this into underfitting: [[Underfitting Playbook]].

## Links
Related: [[Bias-Variance Tradeoff]], [[Model Performance Diagnosis Flowchart]].
