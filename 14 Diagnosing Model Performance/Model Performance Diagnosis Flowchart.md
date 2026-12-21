---
tags: [diagnostics, workflow, moc]
status: complete
---

# Model Performance Diagnosis Flowchart

Start here when a model underperforms. Each terminal node points to a detailed note.

```mermaid
flowchart TD
  A["Poor performance"] --> B{"Is training loss decreasing?"}
  B -- "No" --> C["Pipeline or optimization bug: Training Debugging Playbook"]
  B -- "Yes" --> D{"Train error close to the reference level?"}
  D -- "No" --> E["High avoidable bias: Underfitting Playbook"]
  D -- "Yes" --> F{"Validation error close to train error?"}
  F -- "No" --> G["High variance: Overfitting Playbook"]
  F -- "Yes" --> H{"Test error close to validation error?"}
  H -- "No" --> I["Validation overfit or split issue: Leakage Detection, Train Validation Test Splits"]
  H -- "Yes" --> J{"Deployment error close to test error?"}
  J -- "No" --> K["Distribution shift: Distribution Shift Detection"]
  J -- "Yes" --> L["Slice-level analysis: Error Analysis and Slice Discovery"]
```

## Decomposition of the gap to target
$$\text{deployment error}=\underbrace{\text{Bayes error}}_{\text{irreducible}}+\underbrace{(\text{train}-\text{reference})}_{\text{avoidable bias}}+\underbrace{(\text{val}-\text{train})}_{\text{variance}}+\underbrace{(\text{test}-\text{val})}_{\text{val overfit}}+\underbrace{(\text{deploy}-\text{test})}_{\text{shift}}$$
The reference level is human performance or the best available proxy for Bayes error ([[Establishing Baselines and Bayes Error Estimates]]). The largest term tells you where to work first. Do not fix the variance term while avoidable bias is large.

## Branch notes
- **Not learning** ([[Training Debugging Playbook]], [[Loss Not Decreasing]], [[NaN and Inf Losses]], [[Vanishing and Exploding Gradients]]).
- **Underfitting** ([[Underfitting Playbook]]): raise capacity, improve features, reduce regularization, train longer, fix the optimizer or schedule.
- **Overfitting** ([[Overfitting Playbook]]): more or better data, augmentation, weight decay, dropout, early stopping, smaller model, ensembling.
- **Metric mismatch**: aggregate metric hides failures; check [[Metric Selection and Business Alignment]], [[When Metrics Disagree]], [[Calibration Failures]].
- **Data issues**: [[Label Noise Diagnosis]], [[Spurious Correlations and Shortcut Learning]], [[Class Imbalance Failure Modes]].
- **Architecture-specific**: see the Architecture-Specific Failure Modes block in [[MOC - Diagnosing Model Performance]].

## Quick sanity checks before deep dives
1. Beat a trivial baseline? ([[Baselines and Human-Level Performance]])
2. Overfit a small subset? ([[Training Debugging Playbook]])
3. Same preprocessing and mode at train and evaluation? ([[Train-Test Mismatch]])
4. Result stable across seeds? ([[Reproducibility and Seed Variance]])
5. Is the evaluation metric measuring what you care about? ([[Classification Metrics]], [[Regression Metrics]])

## Links
Related: [[Bias-Variance Tradeoff]], [[Learning Curves]], [[Bias-Variance Diagnosis in Practice]].
