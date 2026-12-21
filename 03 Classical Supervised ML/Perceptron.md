---
tags: [supervised, linear-models, online]
status: complete
---

# Perceptron

## Algorithm
Labels $y\in\{\pm1\}$, prediction $\operatorname{sign}(w^\top x)$ (bias absorbed). For each example, if $y_iw^\top x_i\le0$ (mistake): $w\leftarrow w+y_ix_i$ (Rosenblatt 1958). It is SGD on the loss $\max(0,-y\,w^\top x)$ with step 1.

## Convergence theorem
If the data are linearly separable with margin $\gamma$ ($y_iw^{*\top}x_i\ge\gamma$, $\lVert w^*\rVert=1$) and $\lVert x_i\rVert\le R$, the perceptron makes at most $(R/\gamma)^2$ mistakes (Novikoff 1962). Proof: each mistake raises $w^\top w^*$ by at least $\gamma$ and $\lVert w\rVert^2$ by at most $R^2$; so $M\gamma\le w^\top w^*\le\lVert w\rVert\le R\sqrt M$ ([[Online Learning and Regret]]). The bound is independent of dimension and sample size.

## Limits
Non-separable data: never converges (weights cycle); use averaged or voted perceptron, or margin-based (soft) variants ([[Support Vector Machines]]). It finds some separating hyperplane, not the max-margin one, and yields no probabilities ([[Logistic Regression]]). XOR is not separable (Minsky and Papert 1969), motivating multilayer networks ([[Multilayer Perceptrons]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Never stops | Non-separable | Mistake count per epoch | Averaged perceptron, soft margin |
| Order-dependent solution | Online updates | Shuffle runs | Average weights |
| Poor on unscaled data | Large $R$ | Feature scale | Standardize |

## Links
Related: [[Margin Theory]], [[Stochastic Gradient Descent]].
