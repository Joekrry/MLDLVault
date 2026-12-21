---
tags: [probability, exponential-family, glm]
status: complete
---

# Exponential Family

## Definition
$p(x\mid\eta)=h(x)\exp\big(\eta^\top T(x)-A(\eta)\big)$ with natural parameters $\eta$, sufficient statistics $T(x)$, base measure $h$, and log-partition $A(\eta)=\ln\int h\,e^{\eta^\top T}dx$.
Members: Gaussian, Bernoulli, Categorical, Poisson, Gamma, Beta, Dirichlet, Exponential.

## Properties
- $\nabla A(\eta)=\mathbb E[T(X)]$ and $\nabla^2A(\eta)=\operatorname{Cov}[T(X)]\succeq0$, so $A$ is convex and the log-likelihood is concave in $\eta$: MLE is a convex problem.
- **MLE moment matching:** for i.i.d. data, $\nabla A(\hat\eta)=\frac1n\sum T(x_i)$: the model's expected sufficient statistics equal the empirical ones.
- **Sufficiency:** $T(x)$ summarizes the data for inference (Pitman-Koopman-Darmois: finite-dimensional sufficient statistics essentially characterize the family).
- **Conjugate priors** exist: $p(\eta)\propto\exp(\chi^\top\eta-\nu A(\eta))$ ([[Bayes Theorem and Conjugate Priors]]).
- Maximum entropy with constraints $\mathbb E[T]=m$ yields this form ([[Maximum Entropy Principle]]).

## Example: Bernoulli
$p(x)=\exp(x\ln\frac p{1-p}+\ln(1-p))$: $\eta=\ln\frac p{1-p}$ (logit), $A(\eta)=\ln(1+e^\eta)$, $A'(\eta)=\sigma(\eta)=p$.

## GLMs
Model $y\mid x$ in an exponential family with mean $\mu=g^{-1}(w^\top x)$. The canonical link sets $\eta=w^\top x$: identity for Gaussian (linear regression), logit for Bernoulli (logistic regression), log for Poisson. With the canonical link the log-likelihood gradient is $X^\top(y-\mu)$, which gives the softmax-CE gradient $p-y$ ([[Backpropagation]]).

## Pitfalls
Not every useful distribution is in the family (Student-$t$, mixtures). Natural versus mean parameterization matters for optimization: natural gradients are simple in mean parameters.

## Links
Related: [[Fisher Information and Cramer-Rao Bound]], [[Maximum Likelihood Estimation]].
