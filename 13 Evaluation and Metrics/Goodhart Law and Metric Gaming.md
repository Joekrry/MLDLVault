---
tags: [evaluation, proxies, pitfalls]
status: complete
---

# Goodhart Law and Metric Gaming

Goodhart's law, in Strathern's phrasing: when a measure becomes a target, it ceases to be a good measure. In ML, a metric is a proxy for the true objective, and optimizing it hard exposes the gap.

## Mechanisms
- **Regressional:** selecting the best of many candidates by a noisy proxy picks up noise; the winner's true value is lower than its proxy score.
- **Extremal:** the proxy-objective relationship holds in the typical range and fails at the extremes optimization reaches.
- **Causal:** optimizing a correlate that does not cause the goal (click rate vs. satisfaction).
- **Adversarial:** an agent or system exploits the metric directly. In reinforcement learning this is specification gaming or reward hacking; in reward-model-guided training, over-optimization against the reward model reduces true quality beyond a point (Gao et al. 2023).

See Manheim and Garrabrant (2018) for a taxonomy.

## Examples in ML practice
- Optimizing leaderboard score through test-set tuning ([[Benchmark Design and Test Set Reuse]]).
- Recommenders maximizing engagement at the expense of long-term retention.
- Classifiers exploiting dataset artifacts ([[Spurious Correlations and Shortcut Learning]]).
- Models trained against automatic metrics (BLEU, ROUGE) that diverge from human judgment.

## Mitigations
- Use several metrics including guardrails; monitor them together ([[Metric Selection and Business Alignment]]).
- Validate proxies against the true objective with fresh data and online tests ([[Offline versus Online Evaluation]]).
- Limit optimization pressure: early stopping against proxies, held-out and rotating evaluation sets, regularization toward a reference policy.
- Audit failures with qualitative [[Error Analysis and Slice Discovery]].

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Metric rising, quality (human review) flat or down | Over-optimization | Periodic human evaluation | Stop earlier, better proxy |
| Gains concentrated on one slice | Metric exploit | Slice breakdown | Add guardrails |

## References
- Manheim and Garrabrant (2018). Categorizing Variants of Goodhart's Law. arXiv:1803.04585.
- Gao, Schulman and Hilton (2023). Scaling Laws for Reward Model Overoptimization. ICML.

## Links
Related: [[Overfitting Playbook]], [[Ablation Studies]].
