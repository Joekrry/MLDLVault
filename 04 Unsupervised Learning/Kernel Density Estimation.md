---
tags: [unsupervised, density-estimation, nonparametric]
status: complete
---

# Kernel Density Estimation

## Estimator
$\hat p_h(x)=\frac1{nh^d}\sum_{i=1}^nK\!\big(\frac{x-x_i}h\big)$ with kernel $K$ (Gaussian, Epanechnikov; integrates to 1) and bandwidth $h$. Smooths the empirical distribution: a bump at each sample.

## Bias and variance
For smooth $p$ in 1D: $\text{Bias}\approx\frac{h^2}2\mu_2(K)p''(x)$, $\text{Var}\approx\frac{R(K)p(x)}{nh}$ ([[Bias-Variance Tradeoff]]). Minimizing asymptotic MISE gives $h^*\propto n^{-1/5}$ and MISE $\propto n^{-4/5}$; in $d$ dimensions the rate is $n^{-4/(4+d)}$, so KDE degrades quickly with dimension ([[Curse of Dimensionality]]). Kernel shape matters little; bandwidth dominates.

## Bandwidth selection
Rules of thumb: Silverman $h=0.9\min(\hat\sigma,\text{IQR}/1.34)n^{-1/5}$ (assumes near-Gaussian; oversmooths multimodal data); Scott's rule; likelihood cross-validation (maximize leave-one-out $\sum\ln\hat p_{-i}(x_i)$, [[Cross-Validation]]); least-squares CV; plug-in (Sheather-Jones) methods. Adaptive/variable bandwidths for varying density; per-dimension bandwidth matrices for anisotropic data.

## Uses
Density visualization, modes (mean shift, [[Mean Shift]]), anomaly scoring (low density, [[Isolation Forest]], [[Local Outlier Factor]]), class-conditional density estimation, smoothing for ROC/score distributions ([[Calibration]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Spiky estimate | $h$ too small | Plot | Increase $h$ |
| Merged modes | $h$ too large | Compare $h$ values | Decrease $h$ |
| Mass outside valid support | Boundary effect (e.g. positive data) | Support | Reflection, log transform, boundary kernels |
| Useless in high $d$ | Sparse data | Dimension | Reduce dimension |
| Poor tails | Fixed bandwidth | Tail behavior | Adaptive bandwidth |

## Links
Related: [[Gaussian Mixture Models and EM]], [[Estimators Bias and Consistency]].
