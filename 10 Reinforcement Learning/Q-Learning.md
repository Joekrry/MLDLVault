---
tags: [reinforcement-learning, q-learning, off-policy]
status: complete
---

# Q-Learning

## Update
$$Q(s,a)\leftarrow Q(s,a)+\alpha\Big[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\Big]$$
(Watkins 1989). **Off-policy:** the target uses the greedy action regardless of the action actually taken, so it learns $Q^*$ while following an exploratory behavior policy (e.g. $\varepsilon$-greedy) ([[Exploration versus Exploitation]]). Contrast SARSA's on-policy target ([[Temporal Difference Learning]]).

## Convergence
For tabular Q-learning with every state-action pair visited infinitely often and step sizes with $\sum\alpha=\infty$, $\sum\alpha^2<\infty$, $Q_t\to Q^*$ w.p. 1 (Watkins and Dayan 1992), via stochastic approximation of the Bellman optimality contraction ([[Bellman Equations]]). Finite-sample rates depend on $\gamma$ and the exploration; polynomial in $1/(1-\gamma)$.

## Overestimation bias
$\mathbb E[\max_aQ(s,a)]\ge\max_a\mathbb E[Q(s,a)]$: maximizing noisy estimates yields positive bias, propagated by bootstrapping (Jensen, [[Convex Sets and Functions]]). **Double Q-learning** (van Hasselt 2010) decouples action selection from evaluation with two estimators: $Q_A(s,a)\leftarrow\dots+\gamma Q_B(s',\arg\max_{a'}Q_A(s',a'))$ ([[DQN and Extensions]]).

## Practical
Tabular for small discrete problems; optimistic initialization encourages exploration; decaying $\varepsilon$ and $\alpha$; continuous actions need other methods (max over actions intractable; [[DDPG TD3 and SAC]]). Function approximation destabilizes ([[Function Approximation and the Deadly Triad]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Overestimated values | Max bias | Double Q |
| No learning | Insufficient exploration | $\varepsilon$ schedule, optimism |
| Oscillation | Constant large $\alpha$ | Decay $\alpha$ |

## Links
Related: [[Dynamic Programming]], [[DQN and Extensions]].
