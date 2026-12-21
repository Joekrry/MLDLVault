---
tags: [statistics, causality]
status: complete
---

# Causal Inference Basics

## Association is not causation
A model estimating $P(Y\mid X)$ answers prediction questions; causal questions ask about interventions, $P(Y\mid do(X=x))$. Confounders $Z$ affecting both $X$ and $Y$ create spurious association. **Simpson's paradox:** an association within every subgroup can reverse after aggregation when group membership confounds treatment and outcome.

## Frameworks
- **Potential outcomes:** each unit has $Y(1),Y(0)$; the causal effect $Y(1)-Y(0)$ is never observed both ways (fundamental problem). Average treatment effect $\text{ATE}=\mathbb E[Y(1)-Y(0)]$. Under randomization, $\text{ATE}=\mathbb E[Y\mid T=1]-\mathbb E[Y\mid T=0]$ ([[Offline versus Online Evaluation]]).
- **Structural causal models/DAGs** (Pearl): graphs encode assumptions; **do-calculus** gives rules to convert interventional into observational quantities. **Backdoor adjustment:** if $Z$ blocks all backdoor paths, $P(y\mid do(x))=\sum_zP(y\mid x,z)P(z)$. Conditioning on colliders (common effects) or mediators can introduce bias.

## Estimation under unconfoundedness
Assume $(Y(0),Y(1))\perp T\mid Z$ and overlap $0<P(T=1\mid Z)<1$. Estimators: regression adjustment, **propensity scores** $e(z)=P(T=1\mid z)$ with inverse-probability weighting $\hat\tau=\frac1n\sum\big[\frac{T Y}{e}-\frac{(1-T)Y}{1-e}\big]$, matching, doubly robust methods. Instrumental variables, difference-in-differences and regression discontinuity handle some unobserved confounding.

## Pitfalls
Untestable assumptions (no unmeasured confounding); poor overlap yields extreme weights; adjusting for post-treatment variables; ML model feature importance is not causal effect ([[Spurious Correlations and Shortcut Learning]]).

## Links
Related: [[Probability Axioms and Conditioning]], [[Causal Machine Learning]].
