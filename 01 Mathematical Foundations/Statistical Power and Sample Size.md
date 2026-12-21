---
tags: [statistics, power, experiment-design]
status: complete
---

# Statistical Power and Sample Size

## Power
Power $=P(\text{reject }H_0\mid H_1\text{ true})=1-\beta$ depends on effect size, noise, $n$ and $\alpha$. Underpowered studies miss real effects and, when they do find significance, overestimate effect sizes (winner's curse).

## Sample size for a two-sample mean difference
With equal group sizes, common standard deviation $\sigma$, target difference $\delta$:
$$n\text{ per group}\approx\frac{2\sigma^2(z_{1-\alpha/2}+z_{1-\beta})^2}{\delta^2}.$$
For $\alpha=0.05$, power 0.8: $n\approx15.7(\sigma/\delta)^2$. Halving the detectable effect quadruples the sample size.

## Proportions and metrics
For an error-rate difference $p_1$ vs $p_2$: $n\approx\frac{(z_{1-\alpha/2}+z_{1-\beta})^2[p_1(1-p_1)+p_2(1-p_2)]}{(p_1-p_2)^2}$. Detecting a 1-point gain on a 90% accuracy benchmark needs thousands of test examples; paired designs on the same examples need fewer ([[Statistical Comparison of Models]]).

## Effect sizes
Cohen's $d=\delta/\sigma$ (small 0.2, medium 0.5, large 0.8 as rough conventions); report with intervals ([[Confidence and Credible Intervals]]).

## Practice
Do power analysis before the experiment ([[Offline versus Online Evaluation]]); use pilot data for $\sigma$; variance reduction (paired designs, CUPED-style covariate adjustment) increases power; avoid post-hoc power from the observed effect.

## Links
Related: [[Hypothesis Testing and p-values]], [[Multiple Testing Corrections]].
