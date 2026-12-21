---
tags: [supervised, multiclass, multilabel]
status: complete
---

# Multiclass and Multilabel Strategies

## Multiclass from binary classifiers
| Strategy | Scheme | Cost | Notes |
|---|---|---|---|
| One-vs-rest (OvR) | $K$ classifiers (class vs rest); predict argmax score | $K$ models on full data | Scores must be comparable; imbalanced subproblems |
| One-vs-one (OvO) | $\binom K2$ classifiers; vote | Many small models | Good for kernel SVMs (smaller subproblems) |
| ECOC | Codeword per class; decode by nearest code | Code length | Error-correcting redundancy (Dietterich and Bakiri 1995) |
| Native multiclass | Softmax regression, trees, $k$-NN, neural nets | One model | Preferred when available ([[Softmax Regression]]) |
Consistent calibration across OvR scores may be poor; coupling via pairwise-probability methods or calibration helps ([[Calibration]]).

## Multilabel
Each example can have several labels $y\in\{0,1\}^K$.
- **Binary relevance:** independent classifier per label (ignores correlations), with sigmoid outputs and BCE ([[Classification Loss Functions]]).
- **Classifier chains:** predict labels sequentially, conditioning on earlier predictions (order matters).
- **Label powerset:** treat each label combination as a class (exponential, sparse).
- Neural nets: shared representation with $K$ sigmoids; threshold per label ([[Confusion Matrix and Thresholding]]).
Metrics: Hamming loss, subset accuracy (strict), micro/macro $F_1$, ranking measures ([[Multi-class Averaging]], [[Ranking Metrics]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Rare classes never predicted | OvR imbalance | Per-class recall | Class weights, thresholds |
| Inconsistent OvR predictions (ties/none) | Uncalibrated scores | Score distributions | Calibrate, softmax |
| Exploding OvO cost | Large $K$ | $K^2$ | OvR, hierarchical, native |
| Label correlations ignored | Binary relevance | Co-occurrence | Chains, joint models |

## Links
Related: [[Class Imbalance Failure Modes]], [[Structured Prediction]].
