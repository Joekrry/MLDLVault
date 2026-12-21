---
tags: [unsupervised, anomaly-detection, svm]
status: complete
---

# One-Class SVM

## Idea
Estimate the support of the normal data distribution; points outside are anomalies. Schölkopf et al. (2001) formulation: separate the data from the origin in feature space with maximum margin:
$$\min_{w,\xi,\rho}\tfrac12\lVert w\rVert^2+\frac1{\nu n}\sum\xi_i-\rho\quad\text{s.t. }w^\top\phi(x_i)\ge\rho-\xi_i,\ \xi_i\ge0.$$
Decision function $f(x)=\operatorname{sign}\big(\sum\alpha_ik(x_i,x)-\rho\big)$ ([[Kernel Trick and Mercer Theorem]], [[Support Vector Machines]]). With an RBF kernel the data lie on a sphere in feature space and the origin separation yields a tight region around the data. Equivalent to SVDD (smallest enclosing sphere) for RBF kernels.

## The parameter $\nu$
$\nu\in(0,1]$ is an upper bound on the fraction of training outliers and a lower bound on the fraction of support vectors. Kernel width $\gamma$ controls smoothness of the boundary; both require tuning, difficult without labeled anomalies.

## Limitations
Kernel computation $O(n^2$–$n^3)$; sensitive to scaling and bandwidth; assumes training data are mostly normal (contamination shifts boundary); gives a hard boundary and scores that are uncalibrated; high-dimensional performance degrades ([[Curse of Dimensionality]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Everything flagged normal/anomalous | $\gamma$ extreme | Fraction flagged vs $\nu$ | Tune $\gamma$ |
| Poor with unscaled features | Distance dominated | Feature scales | Standardize |
| Slow | Large $n$ | Time | Subsample, SGD-approximations ([[Random Projections and Johnson-Lindenstrauss]]) |

## Links
Related: [[Isolation Forest]], [[Kernel Density Estimation]].
