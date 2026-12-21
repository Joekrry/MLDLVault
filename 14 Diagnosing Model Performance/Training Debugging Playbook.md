---
tags: [diagnostics, debugging, deep-learning]
status: complete
---

# Training Debugging Playbook

Work through the steps in order. Change one thing at a time and keep a log.

## 0. Make runs reproducible
Fix seeds, use a single device, disable nondeterministic augmentation while debugging. See [[Pseudo-Random Numbers and Reproducibility]].

## 1. Inspect the data pipeline
- Decode and view actual batches (images, text, labels) after all transforms.
- Check shapes, dtypes, value ranges, normalization statistics, label distribution.
- Confirm train/validation sets do not overlap ([[Duplicate and Near-Duplicate Detection]], [[Data Leakage]]) and that shuffling is on for training.

## 2. Establish baselines and the expected initial loss
Predict the majority class or the mean; fit a simple model (logistic regression, gradient-boosted trees). With small initial logits and balanced classes:

| Task | Expected initial loss |
|---|---|
| Binary, BCE | $\ln 2\approx0.693$ |
| $C$-class cross-entropy | $\ln C$ (10 classes: 2.303; 1000 classes: 6.908) |
| Regression, MSE | about $\mathrm{Var}(y)$ if the output starts near the mean; about $\mathbb E[y^2]$ if it starts near 0 |

A very different value suggests a bug in the loss, labels, or output scaling. See [[Initialization Diagnosis]].

## 3. Overfit a tiny subset
Train on one batch or 10 to 100 examples with no regularization or augmentation. Training loss should reach near zero (accuracy near 100%). If not, suspect the model code, loss, labels, learning rate, or optimizer wiring; do not scale up yet.

## 4. Check the implementation details
- Loss expects logits or probabilities? PyTorch `CrossEntropyLoss` expects raw logits (applying softmax first is a bug); use `BCEWithLogitsLoss` with raw logits.
- Label dtype and shape; loss reduction; `ignore_index`; broadcasting that turns `(n,)` vs `(n,1)` into an `n x n` loss.
- `zero_grad` called each step; optimizer contains all intended parameters; scheduler stepped correctly.
- `train()` vs `eval()` modes; accidental `no_grad` or `detach`; frozen parameters.
- Gradient check on a small float64 network ([[Gradient Checking]]).

## 5. Tune the learning rate
Run a learning-rate range test ([[Learning Rate Selection]]) and sweep a few orders of magnitude. Learning rate is the most common cause of failures ([[Learning Rate Diagnosis]]).

## 6. Monitor
Log per step: loss, gradient norm, update-to-weight ratio, per-layer activation and gradient statistics ([[Activation and Gradient Monitoring]], [[Update-to-Weight Ratio]]).

## 7. Scale up gradually
Add back the full dataset, then regularization and augmentation, then model size. Compare validation curves ([[Learning Curves]]) at each stage.

## Symptom table
| Symptom | Likely causes | Checks |
|---|---|---|
| Loss constant near initial value | LR too small, dead activations, no gradient flow, labels uncorrelated with inputs, wrong parameter groups | step 3, gradient norms per layer, [[Vanishing and Exploding Gradients]] |
| NaN or Inf loss | LR too high, $\log 0$, division by zero, NaN in inputs, fp16 overflow, exploding gradients | find the first bad step (anomaly detection), inspect inputs, clip gradients, lower LR, use bf16 or loss scaling ([[NaN and Inf Losses]], [[Mixed Precision Failures]]) |
| Loss falls then diverges | LR too high, no warmup, high Adam $\beta_2$ without clipping | warmup, clipping, lower LR ([[Loss Spikes and Instability]]) |
| Train good, validation poor from the start | preprocessing mismatch, leakage in train, batch norm in wrong mode | [[Train-Test Mismatch]] |
| Validation at chance while train improves | misaligned validation labels, memorization | check validation pipeline and label alignment |
| Accuracy stuck at majority-class rate | class imbalance, tiny LR, loss weighting | [[Class Imbalance Failure Modes]] |
| Very noisy loss | small batch, high LR | larger batch, lower LR, smoothing |
| Different result every run | seed variance, nondeterminism | [[Reproducibility and Seed Variance]] |

## Links
Related: [[Model Performance Diagnosis Flowchart]], [[Loss Not Decreasing]], [[Backpropagation]], [[Training Loop Anatomy]].
