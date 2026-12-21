---
tags: [supervised, linear-models, classification]
status: complete
---

# Logistic Regression

## Model
$P(y=1\mid x)=\sigma(w^\top x+b)$, $\sigma(z)=\frac1{1+e^{-z}}$; log-odds linear in $x$. Decision boundary is a hyperplane.

## Derivation
Bernoulli likelihood: $\ell(w)=\sum_i[y_i\ln p_i+(1-y_i)\ln(1-p_i)]$ with $p_i=\sigma(w^\top x_i)$; negative log-likelihood is the cross-entropy ([[Classification Loss Functions]]). Using $\sigma'=\sigma(1-\sigma)$:
$$\nabla\ell=\sum_i(y_i-p_i)x_i=X^\top(y-p),\qquad\nabla^2\ell=-X^\top SX,\ S=\operatorname{diag}(p_i(1-p_i)).$$
The Hessian is negative semidefinite, so the NLL is convex ([[Convex Sets and Functions]]), the canonical-link property of GLMs ([[Exponential Family]], [[Generalized Linear Models]]).

## Optimization
**Newton / IRLS:** $w\leftarrow w+(X^\top SX)^{-1}X^\top(y-p)$, equal to a weighted least-squares step with working response $z=Xw+S^{-1}(y-p)$. Converges in a few iterations; cost $O(nd^2)$. Large data: SGD, L-BFGS ([[Quasi-Newton and L-BFGS]]). Add L2/L1 regularization ([[Regularization as MAP Estimation]]).

## Separability
If the data are linearly separable, the MLE does not exist: $\lVert w\rVert\to\infty$ and probabilities go to 0/1; gradient descent converges in direction to the max-margin classifier ([[Implicit Regularization]]). Regularization fixes this.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Huge coefficients, warnings | (Quasi-)separation, collinearity | Max $\lvert w\rvert$, perfect predictors | Regularize, Firth correction |
| Poor probabilities | Misspecification, imbalance | Reliability diagram | [[Calibration]], more features |
| Slow convergence | Unscaled features | Feature scales | Standardize |
| Imbalance: all-negative predictions | Prior shift | Threshold, class weights | [[Confusion Matrix and Thresholding]] |

## Pitfalls
Coefficients are log-odds ratios, not probabilities; interactions and nonlinearity need explicit features; predicted probabilities are biased with rare events (use prior correction).

## Links
Related: [[Softmax Regression]], [[Perceptron]].
