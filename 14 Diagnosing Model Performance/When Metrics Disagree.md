---
tags: [diagnostics, evaluation, metrics]
status: complete
---

# When Metrics Disagree

Different metrics can rank models differently, or improve in opposite directions. First establish whether the disagreement is **noise**, **definition**, or **substantive**.

## Step 1: Check noise
Compute confidence intervals and seed variance for each metric ([[Confidence Intervals for Metrics]], [[Reproducibility and Seed Variance]]); use paired tests ([[Statistical Comparison of Models]]). Differences within noise are not real disagreements.

## Step 2: Understand what each metric measures
| Disagreement | Typical explanation |
|---|---|
| Accuracy up, $F_1$/recall down | Majority-class improvement; imbalance ([[Classification Metrics]], [[Class Imbalance Failure Modes]]) |
| AUC up, accuracy/precision at threshold down | Ranking improved but calibration or threshold shifted ([[ROC and AUC]], [[Confusion Matrix and Thresholding]]) |
| AUC up, AP down | Improvement in the high-FPR region irrelevant to rare positives ([[Precision-Recall Curves and Average Precision]]) |
| Accuracy up, log loss/Brier worse | Overconfidence ([[Probabilistic Scoring Rules]], [[Calibration Failures]]) |
| RMSE vs MAE | Outliers vs typical errors ([[Regression Metrics]]) |
| Train loss down, validation metric flat/up | Overfitting or surrogate-metric mismatch ([[Surrogate Losses and Calibration]]) |
| Offline metric up, online metric down | Proxy misalignment, exposure bias ([[Offline versus Online Evaluation]]) |
| Automatic metric up, human rating down | Metric gaming ([[Goodhart Law and Metric Gaming]], [[LLM Evaluation]]) |
| Average up, worst-group down | Slice regression ([[Subgroup Performance Gaps]]) |
| Benchmark A up, B down | Different data distributions; tradeoffs |

## Step 3: Decide using the objective
Return to costs and the deployment objective ([[Metric Selection and Business Alignment]]): define a primary metric in advance, guardrail metrics that must not degrade, and the acceptable tradeoffs. Examine the **per-example differences** (which examples got better or worse) with [[Error Analysis and Slice Discovery]]. If tradeoffs are inherent, present the Pareto frontier and operating points rather than a single number.

## Pitfalls
Choosing the metric after seeing results; averaging incompatible metrics; ignoring variance; assuming the training loss is the objective.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Endless back-and-forth on rankings | No pre-registered primary metric | Decide upfront |
| Flip-flopping across runs | Noise | More seeds/data |

## Links
Related: [[Model Performance Diagnosis Flowchart]], [[Ablation Studies]].
