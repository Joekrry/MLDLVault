---
tags: [supervised, glm, exponential-family]
status: complete
---

# Generalized Linear Models

## Structure
Three parts: (1) response $y\mid x$ from an exponential-family distribution with mean $\mu$ ([[Exponential Family]]); (2) linear predictor $\eta=w^\top x$; (3) link function $g(\mu)=\eta$.

## Canonical links
When $g$ is the canonical link (natural parameter equals the linear predictor), the log-likelihood gradient is $X^\top(y-\mu)$ (up to dispersion) and the log-likelihood is concave:
| Distribution | Canonical link | Model |
|---|---|---|
| Gaussian | identity | Linear regression ([[Linear Regression]]) |
| Bernoulli | logit | Logistic regression ([[Logistic Regression]]) |
| Categorical | multinomial logit | Softmax ([[Softmax Regression]]) |
| Poisson | log | Count regression |
| Gamma | inverse (log common) | Positive skewed data |

## Fitting
Iteratively reweighted least squares: repeat $w\leftarrow(X^\top WX)^{-1}X^\top Wz$ with working weights $W$ and response $z$ (Fisher scoring, equal to Newton for canonical links). Regularized GLMs (ridge/lasso/elastic net) are fit by coordinate descent ([[Elastic Net]]). Standard errors from $(X^\top WX)^{-1}$ ([[Fisher Information and Cramer-Rao Bound]]).

## Diagnostics
Deviance residuals; overdispersion check (Pearson $\chi^2/\text{df}\gg1$ for Poisson suggests negative binomial or quasi-Poisson); leverage; separation ([[Regression Diagnostics]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Variance greater than mean in counts | Overdispersion | Negative binomial |
| Excess zeros | Zero inflation | Zero-inflated model |
| Predictions outside valid range | Wrong link | Choose appropriate link |
| Nonlinear effects | Linear predictor | Splines, GAMs ([[Splines and GAMs]]) |

## Links
Related: [[Maximum Likelihood Estimation]], [[Probabilistic Scoring Rules]].
