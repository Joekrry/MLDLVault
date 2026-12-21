---
tags: [reinforcement-learning, bandits, regret]
status: complete
---

# Multi-armed and Contextual Bandits

## Multi-armed bandit
$K$ arms with unknown reward distributions of means $\mu_a$; each round choose an arm and observe only its reward (**bandit feedback**). Minimize **regret** $R_T=T\mu^*-\mathbb E\sum_t\mu_{a_t}$ ([[Online Learning and Regret]]). Lai and Robbins lower bound: $\Omega(\ln T)$ for stochastic bandits; adversarial lower bound $\Omega(\sqrt{KT})$.

## Algorithms
- **$\varepsilon$-greedy:** linear regret with constant $\varepsilon$; $O(\ln T)$ with decaying schedules (needs gap knowledge).
- **UCB1:** play $\arg\max_a\hat\mu_a+\sqrt{\frac{2\ln t}{n_a}}$; regret $O\big(\sum_a\frac{\ln T}{\Delta_a}\big)$ from Hoeffding bounds ([[Concentration Inequalities]]).
- **Thompson sampling:** sample from the posterior of each arm's mean and play the argmax (Beta-Bernoulli posteriors; [[Bayes Theorem and Conjugate Priors]]); matches Lai-Robbins asymptotically and strong empirically.
- **EXP3** (adversarial): exponential weights with importance-weighted loss estimates; regret $O(\sqrt{TK\ln K})$ ([[Online Learning and Regret]]).
- Best-arm identification (pure exploration): successive elimination/halving ([[Hyperparameter Optimization]]).

## Contextual bandits
Each round observes context $x_t$ (user features) and picks an arm; reward depends on $(x,a)$. **LinUCB** (Li et al. 2010): with $\mathbb E[r\mid x,a]=\theta_a^\top x$, maintain ridge estimates $\hat\theta_a=A_a^{-1}b_a$ ($A_a=I+\sum xx^\top$) and choose $\arg\max_a\hat\theta_a^\top x+\alpha\sqrt{x^\top A_a^{-1}x}$; regret $\tilde O(d\sqrt T)$ ([[Ridge Regression]], [[Regularization as MAP Estimation]]). Linear Thompson sampling; neural bandits; policy-based approaches with importance weighting and doubly robust estimators ([[Bias in Recommender Feedback]]). Contextual bandits are RL with $\gamma=0$ and no state dynamics.

## Practice
Delayed/batched feedback, non-stationary rewards (discounted or sliding-window UCB), safe exploration, off-policy evaluation requires logged propensities ([[Offline versus Online Evaluation]]), applications: recommendation, ads, clinical trials, A/B testing ([[Cold Start and Exploration]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Stuck on suboptimal arm | Under-exploration | Optimism, TS |
| Poor with drifting rewards | Stationarity assumption | Windowing/discount |
| Biased evaluation of logged data | Missing propensities | Randomized logging |

## Links
Related: [[Exploration versus Exploitation]], [[Bayesian Optimization]].
