---
tags: [statistics, estimation]
status: complete
---

# Estimators: Bias, Variance and Consistency

## Definitions
An estimator $\hat\theta=T(X_1,\dots,X_n)$ of $\theta$ is a random variable. $\text{Bias}=\mathbb E\hat\theta-\theta$; $\text{MSE}=\mathbb E(\hat\theta-\theta)^2=\text{Bias}^2+\operatorname{Var}(\hat\theta)$ (the same decomposition as [[Bias-Variance Tradeoff]]). **Consistent:** $\hat\theta\to\theta$ in probability. **Efficient:** attains the Cramér-Rao bound ([[Fisher Information and Cramer-Rao Bound]]). **Sufficient:** captures all information about $\theta$ ([[Exponential Family]]).

## Example: variance
$\hat\sigma^2_{\text{MLE}}=\frac1n\sum(x_i-\bar x)^2$ has expectation $\frac{n-1}n\sigma^2$ (biased, since $\bar x$ is fit to the same data); $s^2=\frac1{n-1}\sum(x_i-\bar x)^2$ is unbiased. The biased version has lower MSE for Gaussian data; unbiasedness is not intrinsically desirable.

## Shrinkage
Accepting bias to cut variance can lower MSE: ridge regression, James-Stein estimation (for $d\ge3$ the sample mean is inadmissible under squared error). This is the statistical basis of regularization ([[Regularization as MAP Estimation]]).

## Delta method
If $\sqrt n(\hat\theta-\theta)\Rightarrow\mathcal N(0,\sigma^2)$ and $g'(\theta)\ne0$, then $\sqrt n(g(\hat\theta)-g(\theta))\Rightarrow\mathcal N(0,g'(\theta)^2\sigma^2)$ ([[Taylor Expansion]]).

## Pitfalls
Consistency says nothing about finite-sample behavior; plug-in estimators of nonlinear functions are biased (e.g. $\mathbb E[\hat\theta^2]\ne\theta^2$); estimating entropy or MI from samples is biased ([[Mutual Information]]).

## Links
Related: [[Maximum Likelihood Estimation]], [[Bootstrap and Resampling]].
