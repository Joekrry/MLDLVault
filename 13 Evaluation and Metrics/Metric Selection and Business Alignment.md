---
tags: [evaluation, decision-theory, utility]
status: complete
---

# Metric Selection and Business Alignment

The metric used for model selection should reflect the cost of decisions in deployment, not what is convenient to compute.

## From costs to a metric
With a cost matrix $C(\hat y,y)$ and prediction rule, expected cost per example is $\sum_{y,\hat y}\Pr(\hat y,y)\,C(\hat y,y)$. For binary decisions with FP and FN costs this yields the threshold of [[Confusion Matrix and Thresholding]]. Include benefits of true positives and the capacity of downstream processes (for example, only $m$ cases can be reviewed per day, which makes precision@$m$ the relevant quantity).

## Selection guide
| Situation | Candidate metric |
|---|---|
| Balanced classes, equal costs | Accuracy, log loss |
| Rare positives, review capacity limited | Precision@$k$, PR-AUC ([[Precision-Recall Curves and Average Precision]]) |
| Missed positives costly | Recall at fixed precision floor |
| Probabilities used downstream | Log loss, Brier, calibration ([[Probabilistic Scoring Rules]]) |
| Rankings shown to users | NDCG, MRR ([[Ranking Metrics]]) |
| Errors costly in proportion to size | MAE, RMSE, quantile loss ([[Regression Metrics]]) |

## Practices
- Report a primary metric chosen in advance plus guardrails (latency, fairness gaps, cost) so that improvement on one does not hide harm elsewhere ([[Subgroup Performance Gaps]]).
- Check that offline improvement maps to online outcomes ([[Offline versus Online Evaluation]]).
- Distinguish training loss (differentiable surrogate) from the evaluation metric; they may rank models differently.
- Statistical significance is not practical significance: translate metric differences into units of cost or benefit.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Model improves metric, stakeholders unhappy | Metric misses real cost | Interview, cost review | Redefine with cost matrix |
| Conflicting metrics | Different implicit costs | [[When Metrics Disagree]] | Decide on primary |

## Links
Related: [[Goodhart Law and Metric Gaming]], [[Classification Metrics]].
