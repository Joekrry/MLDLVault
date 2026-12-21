---
tags: [learning-theory, online-learning, regret]
status: complete
---

# Online Learning and Regret

## Protocol
At round $t=1..T$: learner picks $w_t$ (or a prediction), adversary reveals loss $\ell_t$, learner suffers $\ell_t(w_t)$. No distributional assumption. **Regret** against the best fixed comparator: $\text{Regret}_T=\sum_t\ell_t(w_t)-\min_{w\in\mathcal W}\sum_t\ell_t(w)$. Goal: sublinear regret, so average loss approaches the best fixed action.

## Perceptron mistake bound
For linearly separable data with margin $\gamma$ and $\lVert x\rVert\le R$, the perceptron update $w\leftarrow w+yx$ on mistakes makes at most $(R/\gamma)^2$ mistakes (Novikoff 1962), independent of $n$ and dimension. **Proof:** $w^\top w^*$ grows by at least $\gamma$ per mistake while $\lVert w\rVert^2$ grows by at most $R^2$, so $\gamma M\le\lVert w_M\rVert\le R\sqrt M$.

## Hedge / multiplicative weights
With $K$ experts and losses in $[0,1]$, weights $w_{t+1,i}\propto w_{t,i}e^{-\eta\ell_{t,i}}$ give $\text{Regret}_T\le\frac{\ln K}\eta+\frac{\eta T}8$, which with $\eta=\sqrt{8\ln K/T}$ is $O(\sqrt{T\ln K/2})$. Logarithmic dependence on the number of experts; underlies boosting ([[AdaBoost]]).

## Online gradient descent
Zinkevich (2003): for convex losses with $\lVert\nabla\ell_t\rVert\le G$ over a domain of diameter $D$, projected OGD $w_{t+1}=\Pi(w_t-\eta\nabla\ell_t(w_t))$ with $\eta=\frac D{G\sqrt T}$ gets regret $\le DG\sqrt T$; for strongly convex losses, $O(\ln T)$ with $\eta_t\sim1/t$. AdaGrad adapts per coordinate ([[AdaGrad and RMSProp]]).

## Connection to batch learning
Online-to-batch conversion: averaging iterates of an online algorithm with regret $\mathcal R_T$ on i.i.d. data gives excess risk $O(\mathcal R_T/T)$ with high probability, yielding SGD convergence guarantees ([[Stochastic Gradient Descent]]). Bandits and RL extend the framework with partial feedback.

## Links
Related: [[Gradient Descent]], [[Convergence Rates]].
