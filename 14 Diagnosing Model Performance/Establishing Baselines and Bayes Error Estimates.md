---
tags: [diagnostics, baselines, bayes-error]
status: complete
---

# Establishing Baselines and Bayes Error Estimates

A metric value means nothing without reference points. Baselines give the floor a model must beat; a Bayes-error estimate gives the ceiling on what any model can do. The gap between training error and the best available estimate of irreducible error is the avoidable bias ([[Bias-Variance Diagnosis in Practice]]).

## Definitions
For a task with true conditional distribution $p(y\mid x)$, the Bayes error is the error of the optimal predictor, $\varepsilon^*=\mathbb E_x\big[1-\max_y p(y\mid x)\big]$ for 0-1 loss. It is zero only if labels are a deterministic function of the input features. It depends on the features used, not only the task: adding informative features lowers it.

## Baselines, from cheapest up
| Baseline | What it tells you |
|---|---|
| Constant predictor (majority class, mean, median; last value for time series) | Metric floor; exposes imbalance ([[Class Imbalance Failure Modes]]) |
| Simple heuristic or rule | Whether learning adds value over domain logic |
| Linear or logistic regression on standardized features | Signal available to a simple model |
| Gradient-boosted trees (tabular) or a small pretrained model | Strong practical reference with little tuning |
| Previous production model | The bar that actually matters in deployment |
| Human performance | Proxy for Bayes error on perception tasks |

Give each baseline the same data split, features and tuning effort as the proposed model, or the comparison is unfair.

## Estimating Bayes error
- **Human-level error:** use the best attainable group (for example, consensus of experts), not the average annotator. Human error is an upper bound on Bayes error, so using it understates avoidable bias if models can exceed humans.
- **Label agreement:** inter-annotator disagreement gives a rough lower bound on label noise ([[Label Noise Diagnosis]]).
- **Duplicates with conflicting labels:** identical inputs with different labels directly show irreducible noise; the rate gives a lower bound on error for those features.
- **Nearest-neighbor bounds:** the asymptotic 1-NN error $\varepsilon_{1NN}$ satisfies $\varepsilon^*\le\varepsilon_{1NN}\le2\varepsilon^*(1-\varepsilon^*)$ for two classes (Cover and Hart 1967), which gives $\varepsilon^*\ge\tfrac12\big(1-\sqrt{1-2\varepsilon_{1NN}}\big)$. In practice finite-sample, high-dimensional estimates are unreliable.
- **Learning-curve extrapolation:** fit the validation curve to $\varepsilon(n)=\varepsilon_\infty+an^{-b}$ and read $\varepsilon_\infty$ ([[Learning Curves]]). The asymptote is for that model family, not the Bayes error, and extrapolation is uncertain.
- **Best known result:** state of the art on a benchmark is a practical, noisy reference; benchmark labels themselves contain errors.

## Pitfalls
- A zero or near-zero training error does not show the Bayes error is zero; the model may be memorizing noise ([[Overfitting Playbook]]).
- Bayes error is defined for a fixed feature set and loss; changing either changes it.
- Do not treat a model's own best score as Bayes error: it only bounds it from above.

## References
- Cover and Hart (1967). Nearest neighbor pattern classification. IEEE Trans. Information Theory.

## Links
Prerequisites: [[Bias-Variance Tradeoff]]. Related: [[Underfitting Playbook]], [[Model Performance Diagnosis Flowchart]].
