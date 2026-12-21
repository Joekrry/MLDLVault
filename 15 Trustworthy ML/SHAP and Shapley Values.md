---
tags: [trustworthy-ml, interpretability, shapley]
status: complete
---

# SHAP and Shapley Values

## Shapley values
From cooperative game theory: distribute the total payoff among players by their average marginal contribution over all orderings. For features $N$ and value function $v(S)$ (model output when only features in $S$ are "present"):
$$\phi_i=\sum_{S\subseteq N\setminus\{i\}}\frac{\lvert S\rvert!(\lvert N\rvert-\lvert S\rvert-1)!}{\lvert N\rvert!}\big[v(S\cup\{i\})-v(S)\big].$$
**Axioms** (uniquely satisfied by Shapley values): efficiency ($\sum\phi_i=v(N)-v(\emptyset)$, i.e. attributions sum to prediction minus baseline), symmetry, dummy (null-player gets 0), additivity/linearity.

## SHAP
Lundberg and Lee (2017): explanations as **additive feature attribution** $f(x)=\phi_0+\sum_i\phi_i$, with Shapley values as the unique solution satisfying local accuracy, missingness and consistency. The choice of $v(S)$ matters: **interventional** $v(S)=\mathbb E_{X_{\bar S}}[f(x_S,X_{\bar S})]$ (marginal expectation over a background distribution; breaks feature dependence, evaluates off-manifold inputs) versus **conditional** $\mathbb E[f(X)\mid X_S=x_S]$ (respects correlations but can attribute importance to features the model does not use).

## Estimators
- **KernelSHAP:** weighted linear regression over sampled coalitions (model-agnostic, exact in the limit, expensive: $2^d$ coalitions, sampled) ([[LIME]] relation).
- **TreeSHAP** (Lundberg et al. 2020): exact Shapley values for tree ensembles in $O(TLD^2)$ using dynamic programming over paths; the standard for GBDTs/forests ([[XGBoost LightGBM CatBoost]]).
- DeepSHAP/DeepLIFT-based, GradientSHAP/expected gradients for neural nets, sampling approximations (permutation sampling), SAGE for global importance.
Global importance: mean $\lvert\phi_i\rvert$ over data; dependence and beeswarm plots.

## Cautions
Attributions depend on the baseline/background; with correlated features they can be misleading (credit sharing, off-manifold evaluation); Shapley values answer "how is this prediction distributed among features" **not** "what happens if the feature changes" (not causal; [[Causal Inference Basics]]); exact computation exponential; Shapley-based explanations can be manipulated; small-sample noise; users over-interpret ([[Interpretability Overview]], [[Feature Importance and Permutation Importance]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Attributions to unused features | Conditional value function with correlation | Compare interventional vs conditional | Choose appropriately |
| Results vary with background | Baseline sensitivity | Multiple backgrounds | Representative background |
| Slow | KernelSHAP on many features | Runtime | TreeSHAP, sampling, grouping |

## Links
Related: [[Partial Dependence and ICE]], [[Gradient-Based Attribution]].
