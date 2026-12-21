---
tags: [learning-theory, foundations]
status: complete
---

# Supervised Learning Formalism

## Setup
Data $(x,y)\sim\mathcal D$ on $\mathcal X\times\mathcal Y$ (unknown), loss $\ell(h(x),y)$, hypothesis class $\mathcal H$. The **risk** (true/population error) is $R(h)=\mathbb E_{\mathcal D}[\ell(h(x),y)]$. Given i.i.d. sample $S=\{(x_i,y_i)\}_{i=1}^n$, the **empirical risk** is $\hat R_S(h)=\frac1n\sum\ell(h(x_i),y_i)$.

## Empirical risk minimization
$\hat h=\arg\min_{h\in\mathcal H}\hat R_S(h)$ (ERM), usually plus regularization ([[Regularization as MAP Estimation]]). Maximum likelihood is ERM with log loss ([[Maximum Likelihood Estimation]]).

## Error decomposition
With $h^*=\arg\min_{h\in\mathcal H}R(h)$ and Bayes risk $R^*=\inf_hR(h)$ over all functions:
$$R(\hat h)-R^*=\underbrace{R(\hat h)-R(h^*)}_{\text{estimation}}+\underbrace{R(h^*)-R^*}_{\text{approximation}}.$$
Approximation error shrinks as $\mathcal H$ grows; estimation error grows with capacity and shrinks with $n$ (the same trade as [[Bias-Variance Tradeoff]]). A third term, **optimization error**, arises when $\hat h$ is only approximately the ERM. The Bayes risk is the noise floor ([[Bayes Optimal Predictor and Irreducible Error]]).

## Basic bound
Since $\hat R_S(\hat h)\le\hat R_S(h^*)$: $R(\hat h)-R(h^*)\le2\sup_{h\in\mathcal H}\lvert R(h)-\hat R_S(h)\rvert$. Controlling this supremum is **uniform convergence** ([[Uniform Convergence and Generalization Bounds]]).

## Assumptions
I.i.d. sampling from a fixed $\mathcal D$; test data from the same $\mathcal D$. Violated under shift ([[Distribution Shift Detection]]) and with adaptive data reuse ([[Benchmark Design and Test Set Reuse]]).

## Pitfalls
Training loss (surrogate, regularized) differs from the evaluation metric ([[Surrogate Losses and Calibration]]); selecting $h$ using test data invalidates risk estimates.

## Links
Related: [[Generalization Gap]], [[PAC Learning]].
