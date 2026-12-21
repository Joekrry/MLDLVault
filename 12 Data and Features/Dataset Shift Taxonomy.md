---
tags: [data, shift, taxonomy]
status: complete
---

# Dataset Shift Taxonomy

Let training distribution $P_{tr}(x,y)$ and test $P_{te}(x,y)$ differ. Detection methods: [[Distribution Shift Detection]].

| Type | What changes | Invariant | Consequence | Correction |
|---|---|---|---|---|
| **Covariate shift** | $P(x)$ | $P(y\mid x)$ | A well-specified model remains valid but is evaluated/weighted differently; misspecified models degrade | Importance weighting $w(x)=\frac{P_{te}(x)}{P_{tr}(x)}$ via a domain classifier; domain adaptation; robust/expressive models |
| **Prior (label) shift** | $P(y)$ | $P(x\mid y)$ | Posterior $P(y\mid x)$ changes; thresholds off | Reweight by $\frac{P_{te}(y)}{P_{tr}(y)}$; estimate test priors (BBSE, EM of Saerens et al.) ([[Bayes Theorem and Conjugate Priors]]) |
| **Concept shift/drift** | $P(y\mid x)$ | possibly $P(x)$ | Model becomes wrong; labels needed | Retrain, online learning, monitoring ([[Production Degradation]]) |
| **Sample selection bias** | Inclusion depends on $(x,y)$ | — | Biased estimates | Inverse probability weights if selection depends only on $x$ ([[Data Collection and Sampling Bias]]) |
| **Subpopulation shift** | Group proportions change | $P(y\mid x,g)$ per group | Worst-group error matters | Group DRO ([[Subgroup Performance Gaps]]) |
| **Domain shift** | Different domains (sensor, style) | | | Domain generalization/adaptation |
| **Temporal drift** | Any of the above over time | | | Time-based validation |
| **Label/measurement shift** | Annotation process changes | | | Relabel, calibrate |
| **Open-set / novel classes** | New $y$ values | | | OOD detection ([[Overconfidence and OOD Behavior]]) |

## Mathematical notes
Under covariate shift, importance-weighted ERM $\min\frac1n\sum w(x_i)\ell(h(x_i),y_i)$ is consistent but high variance when weights are extreme (clip, normalize) ([[Sampling Methods]]). Under label shift with known confusion matrix $C$ ($C_{ij}=P(\hat y=i\mid y=j)$), $\mu_{\hat y}=Cq_y$ identifies test priors $q_y=C^{-1}\mu_{\hat y}$. The i.i.d. assumption underlying generalization bounds is violated ([[Supervised Learning Formalism]]).

## Practical identification
Which factor changed is often ambiguous; test feature distributions vs conditional relationships (performance on matched covariate regions); label shift is checkable by comparing predicted-label frequencies with the confusion matrix.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Accuracy drop without feature drift | Concept shift | Fresh labels |
| Weights explode | Poor overlap/support | Clip, restrict to overlap |
| Miscalibrated after deploy | Prior shift | Recalibrate |

## Links
Related: [[Train-Test Mismatch]], [[Transfer Learning]].
