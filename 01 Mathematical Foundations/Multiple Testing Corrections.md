---
tags: [statistics, testing, multiplicity]
status: complete
---

# Multiple Testing Corrections

## Problem
With $m$ independent true-null tests at level $\alpha$, the chance of at least one false positive is $1-(1-\alpha)^m$ (64% for $m=20$, $\alpha=0.05$). This arises with many features, subgroups, metrics, hyperparameter configs or model comparisons ([[Hyperparameter Optimization]]).

## Error rates
**FWER:** probability of at least one false rejection. **FDR:** expected proportion of false discoveries among rejections.

## Methods
| Method | Control | Procedure |
|---|---|---|
| Bonferroni | FWER | Reject if $p_i\le\alpha/m$; valid under any dependence; conservative |
| Holm | FWER | Sort $p_{(1)}\le\dots$; reject while $p_{(k)}\le\alpha/(m-k+1)$; uniformly more powerful than Bonferroni |
| Benjamini-Hochberg | FDR | Find largest $k$ with $p_{(k)}\le\frac km\alpha$; reject $1..k$; valid for independent or positively dependent tests (BY adjusts for arbitrary dependence) |

Choose FWER when any false claim is costly; FDR for exploratory screening (e.g. genes, features, slices in [[Error Analysis and Slice Discovery]]).

## Pitfalls
Forking paths: the number of implicit comparisons counts even if unreported. Correcting only reported tests understates multiplicity. Selection followed by inference on the same data needs selective-inference methods; report adjusted $p$-values or hold out data.

## Links
Related: [[Hypothesis Testing and p-values]], [[Statistical Comparison of Models]].
