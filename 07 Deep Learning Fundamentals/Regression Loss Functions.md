---
tags: [deep-learning, losses, regression]
status: complete
---

# Regression Loss Functions

## Definitions
With residual $r=y-\hat y$:
| Loss | Formula | Optimal point predictor | Behavior |
|---|---|---|---|
| MSE | $r^2$ | Conditional mean | Sensitive to outliers; gradient $\propto r$ |
| MAE | $\lvert r\rvert$ | Conditional median | Robust; constant-magnitude gradient, non-smooth at 0 |
| Huber | $\tfrac12r^2$ if $\lvert r\rvert\le\delta$, else $\delta(\lvert r\rvert-\tfrac\delta2)$ | Between mean and median | Quadratic near 0, linear in tails; $\delta$ is a scale |
| Log-cosh | $\ln\cosh r$ | Approx. mean, robust | Smooth; $\approx r^2/2$ small, $\approx\lvert r\rvert-\ln2$ large |
| Quantile (pinball) | $\max(\tau r,(\tau-1)r)$ | $\tau$-quantile | Asymmetric; used for intervals |

## Probabilistic view
MSE is the negative log-likelihood of Gaussian noise with fixed variance; MAE corresponds to Laplace noise; Huber to a Gaussian center with exponential tails ([[Maximum Likelihood Estimation]], [[Regularization as MAP Estimation]]). Predicting a variance too ($\mathcal N(\mu,\sigma^2)$ with the NLL $\tfrac{r^2}{2\sigma^2}+\tfrac12\ln\sigma^2$) gives heteroscedastic regression; parameterize $\sigma$ through softplus or $\log\sigma$ for stability.

## Choosing
Use MSE for mean estimates with light-tailed noise; MAE or Huber when outliers are present; quantile loss for predictive intervals. Evaluation metric and training loss may differ ([[Regression Metrics]]). Standardize targets so the loss scale and $\delta$ are meaningful.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Fit dominated by few points | Outliers under MSE | Residual histogram | Huber/MAE, clean data |
| Predictions collapse to the mean | Weak signal, wrong scaling | Compare to baseline ([[Baselines and Human-Level Performance]]) | Rescale targets, check inputs |
| Slow convergence near optimum with MAE | Constant-size gradient | Loss plateau noisy | Decay LR, use Huber |
| Variance head diverges | Unbounded $\sigma\to0$ | Min of predicted $\sigma$ | Floor $\sigma$, softplus |

## Pitfalls
Broadcasting an $(n,)$ prediction against an $(n,1)$ target creates an $n\times n$ loss ([[Tensor Shapes and Broadcasting Pitfalls]]).

## Links
Related: [[Classification Loss Functions]], [[Probabilistic Scoring Rules]].
