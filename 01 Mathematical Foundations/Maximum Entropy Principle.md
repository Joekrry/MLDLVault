---
tags: [information-theory, exponential-family]
status: complete
---

# Maximum Entropy Principle

## Principle
Among distributions consistent with known constraints, choose the one with maximum entropy: the least committal given the information (Jaynes).

## Derivation of the exponential family
Maximize $H(p)=-\sum p\ln p$ s.t. $\sum p=1$ and $\mathbb E_p[T_j(x)]=m_j$. Lagrangian: $-\sum p\ln p+\sum_j\eta_j(\sum pT_j-m_j)+\lambda(\sum p-1)$. Setting the derivative w.r.t. $p(x)$ to zero ([[Calculus of Variations]]): $-\ln p-1+\sum\eta_jT_j+\lambda=0$, so
$$p(x)=\exp\big(\eta^\top T(x)-A(\eta)\big),$$
the exponential family ([[Exponential Family]]) with $\eta$ chosen to match the constraints. Entropy is concave, so the solution is the unique maximizer.

## Examples
| Constraints | Maximum-entropy distribution |
|---|---|
| Support $[a,b]$ only | Uniform |
| Mean $\mu$, variance $\sigma^2$ on $\mathbb R$ | Gaussian |
| Mean on $[0,\infty)$ | Exponential |
| Mean and normalization on finite set | Softmax/Boltzmann |
| $\mathbb E\lvert x-\mu\rvert$ fixed | Laplace |

## Connections
Logistic regression/softmax is the max-entropy model matching feature expectations (dual of maximum likelihood in log-linear models); Boltzmann distributions in energy-based models; entropy regularization in RL (soft actor-critic) encourages exploration.

## Pitfalls
The result depends on the chosen constraints (statistics) and the base measure; with continuous variables the entropy depends on the parameterization ([[Integration and Change of Variables]]). It is a modeling principle, not a law of nature.

## Links
Related: [[Entropy and Cross-Entropy]], [[Common Continuous Distributions]].
