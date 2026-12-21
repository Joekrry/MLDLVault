---
tags: [information-theory, mdl, model-selection]
status: complete
---

# Minimum Description Length and Compression

## Principle
Prefer the hypothesis that gives the shortest total description of the data: $L(H)+L(D\mid H)$, the cost of the model plus the cost of the data given the model. Since $-\log_2p(D\mid H)$ is the code length (Shannon, [[Entropy and Cross-Entropy]]), MDL balances fit against complexity, an Occam razor expressed in bits. Learning is compression: a model that generalizes captures regularities that shorten the description.

## Links to other criteria
- **BIC:** $\ln p(D\mid\hat\theta)-\frac k2\ln n$, a large-$n$ approximation to the Bayesian evidence and a crude two-part MDL.
- **MAP/regularization:** a prior $p(\theta)$ is a code for parameters, so $-\ln p(\theta)$ is the model cost ([[Regularization as MAP Estimation]], [[Maximum A Posteriori and Bayesian Inference]]).
- **Prequential/online codes:** encode data sequentially using predictions from a model trained on earlier data; total cost equals cumulative log loss ($\sum-\ln p(x_t\mid x_{<t})$); Blier and Ollivier (2018) use this to argue deep networks compress data well when training is counted. Cross-entropy on held-out data measures compression rate.
- **Normalized maximum likelihood** gives a minimax-optimal universal code.

## Pitfalls
Two-part codes depend on how parameters are encoded (precision, prior); naive parameter counts misprice neural networks (weights are far from incompressible); results depend on the chosen model class. MDL is a principle, not an algorithm.

## Links
Related: [[Information Bottleneck]], [[Overparameterization and Lottery Ticket]].
