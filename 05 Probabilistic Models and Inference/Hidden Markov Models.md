---
tags: [probabilistic-models, sequences, latent-variable]
status: complete
---

# Hidden Markov Models

## Model
Hidden states $z_t\in\{1..K\}$ form a Markov chain with transition matrix $A_{ij}=p(z_t=j\mid z_{t-1}=i)$ and initial $\pi$; observations $x_t\sim p(x_t\mid z_t)$ (emission, e.g. Gaussian or categorical). Joint $p(x_{1:T},z_{1:T})=\pi_{z_1}\prod_tA_{z_{t-1}z_t}\prod_tp(x_t\mid z_t)$ ([[Stochastic Processes]], [[Bayesian Networks]]).

## Inference tasks
- **Filtering** $p(z_t\mid x_{1:t})$, **smoothing** $p(z_t\mid x_{1:T})$, **likelihood** $p(x_{1:T})$, **decoding** $\arg\max_zp(z\mid x)$.
- **Forward:** $\alpha_t(j)=p(x_{1:t},z_t=j)=p(x_t\mid j)\sum_i\alpha_{t-1}(i)A_{ij}$. Likelihood $=\sum_j\alpha_T(j)$. **Backward:** $\beta_t(i)=p(x_{t+1:T}\mid z_t=i)=\sum_jA_{ij}p(x_{t+1}\mid j)\beta_{t+1}(j)$. Smoothed marginal $\gamma_t(i)\propto\alpha_t(i)\beta_t(i)$; pairwise $\xi_t(i,j)\propto\alpha_t(i)A_{ij}p(x_{t+1}\mid j)\beta_{t+1}(j)$. Cost $O(TK^2)$ (instance of sum-product on a chain, [[Factor Graphs and Belief Propagation]]). Use scaling or log-space to avoid underflow ([[Numerical Stability Tricks]]).
- **Viterbi:** dynamic programming for the best state sequence: $\delta_t(j)=\max_i\delta_{t-1}(i)A_{ij}\,p(x_t\mid j)$ with backpointers.

## Learning: Baum-Welch (EM)
E-step: $\gamma,\xi$ by forward-backward. M-step: $\hat A_{ij}=\frac{\sum_t\xi_t(i,j)}{\sum_t\gamma_t(i)}$, $\hat\pi=\gamma_1$, emission parameters by $\gamma$-weighted MLE ([[Expectation Maximization]]). Local optima: use several initializations (k-means for emissions).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Unused states / collapse | Too many states, bad init | Fewer states, BIC |
| Implausibly short state durations | Geometric duration assumption | Hidden semi-Markov models |
| Zero probabilities | Unseen emissions/transitions | Smoothing, priors |
| Underflow | Long sequences | Scaled forward-backward |

## Links
Related: [[Kalman Filter and State-Space Models]], [[Structured Prediction]].
