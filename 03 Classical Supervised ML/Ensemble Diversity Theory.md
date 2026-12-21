---
tags: [supervised, ensembles, theory]
status: complete
---

# Ensemble Diversity Theory

## Ambiguity decomposition
For an ensemble $\bar f=\sum_iw_if_i$ ($w_i\ge0$, $\sum w_i=1$) under squared error (Krogh and Vedelsby 1995):
$$(\bar f-y)^2=\sum_iw_i(f_i-y)^2-\sum_iw_i(f_i-\bar f)^2.$$
The ensemble error equals the average member error **minus** the **ambiguity** (diversity: spread of members around the ensemble mean). Hence ensemble error is never worse than the average member error, and increasing diversity at equal member accuracy lowers it. Proof: expand $(f_i-y)^2=(f_i-\bar f)^2+2(f_i-\bar f)(\bar f-y)+(\bar f-y)^2$ and sum with weights (the cross term vanishes).

## Bias-variance-covariance
For equal-weight averaging of $M$ estimators: $\mathbb E[(\bar f-y)^2]=\overline{\text{bias}}^2+\frac1M\overline{\text{var}}+\big(1-\frac1M\big)\overline{\text{cov}}$ (Ueda and Nakano 1996): the covariance between members matters; negatively correlated errors help most ([[Bias-Variance Tradeoff]], [[Expectation Variance and Covariance]]).

## Diversity sources
Different data (bagging, [[Bagging and Variance Reduction]]), features (random subspaces, [[Random Forests]]), initializations/seeds, architectures, hyperparameters, training objectives, or algorithms. Deep ensembles of networks with different random seeds improve accuracy, calibration and uncertainty (Lakshminarayanan et al. 2017; [[Bayesian Deep Learning]]).

## Classification
No exact analogue of the ambiguity decomposition for 0-1 loss; majority voting of independent classifiers with accuracy $>0.5$ improves with $M$ (Condorcet), but correlated errors limit gain. Accuracy and diversity trade off: pushing diversity can lower individual accuracy.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Ensemble no better than best member | Highly correlated errors | Add diverse models |
| One poor member hurts averaging | Equal weights | Weighted/stacked ([[Stacking and Blending]]) |
| Diversity measures disagree | No agreed metric | Use ensemble performance |

## Links
Related: [[Reproducibility and Seed Variance]].
