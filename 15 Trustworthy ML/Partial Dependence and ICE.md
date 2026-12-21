---
tags: [trustworthy-ml, interpretability, effects]
status: complete
---

# Partial Dependence and ICE

## Partial dependence
For feature(s) $S$ and the rest $C$: $\text{PD}_S(x_S)=\mathbb E_{X_C}\big[\hat f(x_S,X_C)\big]\approx\frac1n\sum_{i=1}^n\hat f(x_S,x_{C}^{(i)})$ (Friedman 2001). The average predicted response as $x_S$ varies, marginalizing over the other features' empirical distribution. Visualizes the shape (monotone, threshold, saturating) of a feature's average effect; two-feature plots show interactions.

## ICE
**Individual conditional expectation** (Goldstein et al. 2015): plot $\hat f(x_S,x_C^{(i)})$ for each instance $i$ as a curve; PD is their average. Heterogeneous or crossing curves indicate interactions that PD averages away (e.g. effects of opposite sign cancel to a flat PD). Centered ICE (c-ICE) aligns curves at a baseline; derivative ICE.

## Assumptions and failure cases
- **Independence assumption:** PD marginalizes over $X_C$ as if independent of $X_S$; when features are correlated, evaluating at combinations like (height 190 cm, weight 40 kg) is **off-distribution**, where the model has no training data and predictions are unreliable ([[Feature Importance and Permutation Importance]]).
- **Accumulated Local Effects** (ALE; Apley and Zhu 2020): average local prediction differences within narrow intervals of $x_S$ conditional on it, then accumulate; unbiased under correlation and cheaper; preferred when features correlate.
- Averages hide heterogeneity; extrapolation regions with few data are shown without warning (add rug plots/density); causal interpretation requires a causal model and no confounding ([[Causal Inference Basics]]).
- Interpreting PD for categorical or high-dimensional features is limited; computational cost $O(n\cdot\text{grid})$.

## Use
Understand monotonicity/shape, check sanity (biologically plausible?), detect leakage/odd effects, compare model against domain knowledge; validate constraints ([[Interpretability Overview]]). Monotonic constraints in GBDTs.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Flat PD but strong importance | Interaction cancellation | ICE curves | ICE/c-ICE, interaction plots |
| Weird effect in sparse region | Extrapolation | Data density | ALE, restrict range |
| Misleading with correlated features | Independence assumption | Feature correlations | ALE |

## Links
Related: [[SHAP and Shapley Values]], [[Gradient Boosting]].
