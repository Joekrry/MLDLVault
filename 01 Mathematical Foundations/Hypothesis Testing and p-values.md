---
tags: [statistics, testing]
status: complete
---

# Hypothesis Testing and p-values

## Framework
Null $H_0$ versus alternative $H_1$; test statistic $T$; **p-value** $=P(T\text{ at least as extreme as observed}\mid H_0)$. Reject $H_0$ when $p<\alpha$. **Type I error** (false positive) has probability $\alpha$ under $H_0$; **Type II** (false negative) has probability $\beta$; **power** $=1-\beta$ ([[Statistical Power and Sample Size]]).

## Common tests
| Test | Use |
|---|---|
| $z$/$t$-test | Means (paired, two-sample) |
| $\chi^2$ | Goodness of fit, independence in tables |
| McNemar | Paired binary outcomes ([[Statistical Comparison of Models]]) |
| Wilcoxon, Mann-Whitney | Rank-based, fewer assumptions |
| Permutation test | Exact under exchangeability ([[Bootstrap and Resampling]]) |

## Correct readings
The p-value is **not** the probability that $H_0$ is true, nor the probability of replication, and says nothing about effect size. A small p-value with large $n$ can be a trivial effect; a large p-value does not prove no effect (low power). Report effect sizes with intervals ([[Confidence and Credible Intervals]]).

## Misuse
Multiple comparisons inflate false positives ([[Multiple Testing Corrections]]); p-hacking (trying analyses until $p<0.05$); optional stopping inflates Type I error unless sequential methods are used ([[Offline versus Online Evaluation]]); tuning on test data ([[Benchmark Design and Test Set Reuse]]).

## Links
Related: [[Statistical Comparison of Models]].
