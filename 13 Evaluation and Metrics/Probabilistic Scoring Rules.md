---
tags: [evaluation, probability, calibration]
status: complete
---

# Probabilistic Scoring Rules

A scoring rule $S(q,y)$ assigns a loss to a predicted distribution $q$ when outcome $y$ occurs. It is **proper** if the expected loss under the true distribution $p$ is minimized by $q=p$, and **strictly proper** if only by $q=p$. Strictly proper rules reward honest probabilities.

## Common rules
| Rule | Formula (binary, $\hat p=q(y=1)$) | Notes |
|---|---|---|
| Log loss (negative log-likelihood) | $-y\ln\hat p-(1-y)\ln(1-\hat p)$ | Strictly proper; unbounded; penalizes confident errors heavily |
| Brier score | $(\hat p-y)^2$ | Strictly proper; bounded in $[0,1]$ |
| Spherical score | $\hat p_y/\lVert\hat p\rVert_2$ | Strictly proper, rarely used |

For $K$ classes, multi-class Brier is $\sum_k(\hat p_k-\mathbb 1[y=k])^2$.
Accuracy and 0-1 loss are not strictly proper for probabilities, and AUC ignores calibration entirely ([[ROC and AUC]]).

## Derivation: log loss is proper
Expected loss under true $p$: $-\sum_y p(y)\ln q(y)$, which is the cross-entropy $H(p,q)=H(p)+\mathrm{KL}(p\Vert q)\ge H(p)$ with equality iff $q=p$. See [[Maximum Likelihood Estimation]].

## Brier decomposition
Group predictions into bins $b$ with mean forecast $\bar p_b$, observed frequency $\bar o_b$, base rate $\bar o$:
$$\text{Brier}=\underbrace{\tfrac1n\textstyle\sum_b n_b(\bar p_b-\bar o_b)^2}_{\text{reliability (miscalibration)}}-\underbrace{\tfrac1n\textstyle\sum_b n_b(\bar o_b-\bar o)^2}_{\text{resolution}}+\underbrace{\bar o(1-\bar o)}_{\text{uncertainty}}.$$
This is exact when forecasts are constant within bins (Murphy 1973); otherwise a within-bin variance term appears. Lower reliability term means better calibration ([[Calibration]]); higher resolution means more discriminating forecasts.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Log loss infinite or huge | Predicted 0 or 1 for the wrong class | Clip probabilities; find extreme errors | Label smoothing, calibration |
| Good accuracy, bad log loss | Overconfidence | Reliability diagram | [[Calibration]] |
| Brier hard to interpret | Depends on base rate | Compare to constant-prior Brier | Report skill score $1-\frac{B}{B_{\text{ref}}}$ |

## References
- Gneiting and Raftery (2007). Strictly proper scoring rules, prediction, and estimation. JASA.
- Murphy (1973). A new vector partition of the probability score. Journal of Applied Meteorology.

## Links
Related: [[Classification Metrics]], [[Overconfidence and OOD Behavior]].
