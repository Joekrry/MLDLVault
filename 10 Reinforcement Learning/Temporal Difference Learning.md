---
tags: [reinforcement-learning, td-learning]
status: complete
---

# Temporal Difference Learning

## TD(0)
Update toward a **bootstrapped** target using the next state's current estimate:
$$V(s_t)\leftarrow V(s_t)+\alpha\,\delta_t,\qquad\delta_t=r_{t+1}+\gamma V(s_{t+1})-V(s_t).$$
$\delta_t$ is the **TD error**. Combines MC sampling with DP bootstrapping (Sutton 1988). Learns online, step by step, from incomplete episodes; lower variance than MC (target depends on one reward and one next state) but **biased** by the current estimate; converges for tabular $V^\pi$ under Robbins-Monro step sizes ([[Stochastic Gradient Descent]]).

## $n$-step and TD($\lambda$)
$n$-step return $G_t^{(n)}=\sum_{k=0}^{n-1}\gamma^kr_{t+k+1}+\gamma^nV(s_{t+n})$ interpolates between TD(0) and MC. **$\lambda$-return** $G_t^\lambda=(1-\lambda)\sum_{n\ge1}\lambda^{n-1}G^{(n)}_t$; implemented incrementally with **eligibility traces** $e_t=\gamma\lambda e_{t-1}+\nabla V(s_t)$, update $\theta\leftarrow\theta+\alpha\delta_te_t$ (backward view). $\lambda$ trades bias and variance; $\lambda\approx0.9$ often good.

## Control
**SARSA** (on-policy): $Q(s,a)\leftarrow Q+\alpha[r+\gamma Q(s',a')-Q]$, with $a'$ drawn from the current ($\varepsilon$-greedy) policy; learns the value of the policy it follows, so is safer near hazards (cliff-walking). Expected SARSA averages over next actions (lower variance). Off-policy: [[Q-Learning]].

## Properties
Exploits Markov structure (more data-efficient than MC in Markov problems); sensitive to state aliasing/partial observability; TD with function approximation and off-policy updates can diverge ([[Function Approximation and the Deadly Triad]]). Fixed point of linear TD(0) is the projected Bellman fixed point, not minimal error (Tsitsiklis and Van Roy 1997).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Value divergence | Off-policy + bootstrapping + approximation | Target networks, gradient TD |
| Slow credit propagation | Small $\lambda$/step | $n$-step, traces |
| Bias from bad bootstrap | Poor initialization | Optimistic init, more updates |

## Links
Related: [[Monte Carlo Methods in RL]], [[Actor-Critic Methods]].
