---
tags: [statistics, intervals]
status: complete
---

# Confidence and Credible Intervals

## Frequentist confidence interval
A 95% CI procedure produces intervals that cover the true fixed $\theta$ in 95% of repeated experiments. For one realized interval, $\theta$ is either in it or not; "95% probability that $\theta$ lies in this interval" is not the frequentist claim. Constructions: Wald ($\hat\theta\pm z\,\widehat{\text{SE}}$), likelihood-ratio, Wilson for proportions, bootstrap ([[Confidence Intervals for Metrics]], [[Bootstrap and Resampling]]).

## Bayesian credible interval
An interval containing 95% of the posterior mass, $P(\theta\in I\mid D)=0.95$ ([[Maximum A Posteriori and Bayesian Inference]]). Variants: equal-tailed, highest posterior density (HPD). Depends on the prior.

## Relation
With flat priors and large $n$ they often nearly coincide (Bernstein-von Mises); they differ with small samples, strong priors, bounded parameters.

## Example
Binomial with 7/10 successes: Wald $0.7\pm1.96\sqrt{0.21/10}=[0.42,0.98]$; Beta(1,1) prior posterior Beta(8,4) credible interval about $[0.39,0.89]$ (Wald overreaches 1 near boundaries).

## Pitfalls
Overlapping CIs do not imply no difference; CIs of two groups are not a CI of their difference; coverage of Wald fails for small $n$ or extreme $p$; neither interval covers model misspecification or shift.

## Links
Related: [[Hypothesis Testing and p-values]], [[Estimators Bias and Consistency]].
