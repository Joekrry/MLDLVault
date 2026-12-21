---
tags: [trustworthy-ml, uncertainty, conformal]
status: complete
---

# Conformal Prediction

## Idea
Wrap **any** predictive model to produce prediction sets/intervals with **finite-sample, distribution-free coverage guarantees**, assuming only exchangeability of calibration and test data (Vovk et al.; Angelopoulos and Bates 2021).

## Split conformal
1. Split data: training set (fit $\hat f$) and calibration set of size $n$.
2. Define a **nonconformity score** $s(x,y)$, larger for worse agreement: regression $\lvert y-\hat f(x)\rvert$; classification $1-\hat p_y(x)$ (or adaptive scores such as APS/RAPS accumulating sorted probabilities).
3. Compute scores $s_i$ on calibration data; let $\hat q$ be the $\lceil(n+1)(1-\alpha)\rceil/n$ empirical quantile.
4. Prediction set $C(x)=\{y:s(x,y)\le\hat q\}$.
**Guarantee:** $P(Y_{n+1}\in C(X_{n+1}))\ge1-\alpha$ (and $\le1-\alpha+\frac1{n+1}$ if scores are continuous), marginally over calibration and test draws. Proof: rank of the test score among $n+1$ exchangeable scores is uniform ([[Probability Axioms and Conditioning]]).

## Variants
Full/jackknife+/CV+ (use data more efficiently), **conformalized quantile regression** (CQR: adaptive interval widths from quantile models; [[Quantile and Robust Regression]]), class-conditional (Mondrian) conformal for per-class coverage, weighted conformal under covariate shift (reweight by likelihood ratios; [[Dataset Shift Taxonomy]]), conformal risk control (control general losses), time-series/adaptive conformal inference (online adjustment of $\alpha$ under drift).

## Limitations
Coverage is **marginal**, not conditional on $x$ (can under-cover hard subgroups; cf. [[Subgroup Performance Gaps]]); needs exchangeability (violated by shift/time series); set size reflects model quality (large sets signal uncertainty); calibration set size trades off variability of coverage ($\text{Beta}$ distributed); labels needed for calibration.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Coverage below $1-\alpha$ in deployment | Shift, non-exchangeability | Rolling coverage ([[Distribution Shift Detection]]) | Weighted/adaptive conformal |
| Undercoverage on a subgroup | Marginal-only guarantee | Group-wise coverage | Mondrian conformal |
| Uninformatively huge sets | Weak model | Set-size distribution | Better model/score |

## Links
Related: [[Uncertainty Quantification]], [[Calibration]].
