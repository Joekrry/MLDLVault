---
tags: [reinforcement-learning, mdp, foundations]
status: complete
---

# Markov Decision Processes

## Definition
An MDP is a tuple $(\mathcal S,\mathcal A,P,R,\gamma)$: states, actions, transition kernel $P(s'\mid s,a)$, reward $R(s,a)$ (or $R(s,a,s')$), discount $\gamma\in[0,1)$. **Markov property:** next state and reward depend only on the current state and action ([[Stochastic Processes]]). An agent follows a **policy** $\pi(a\mid s)$.

## Objective and value functions
Return $G_t=\sum_{k\ge0}\gamma^kR_{t+k+1}$; goal: maximize $\mathbb E[G_0]$. State value $V^\pi(s)=\mathbb E_\pi[G_t\mid s_t=s]$; action value $Q^\pi(s,a)=\mathbb E_\pi[G_t\mid s_t=s,a_t=a]$; advantage $A^\pi=Q^\pi-V^\pi$. The discount makes returns finite ($\le R_{\max}/(1-\gamma)$) and encodes time preference; $\gamma$ sets an effective horizon $\sim1/(1-\gamma)$. Alternatives: finite horizon, average reward.

## Optimality
There exists a **deterministic stationary** optimal policy for finite discounted MDPs; $V^*(s)=\max_\pi V^\pi(s)$ for all $s$ simultaneously ([[Bellman Equations]]). Policies induce a Markov chain on states with stationary state distribution $d^\pi$ ([[Stochastic Processes]]).

## Extensions
**POMDP:** agent observes $o\sim O(\cdot\mid s)$, not the state; belief states or recurrent policies. **Constrained MDPs** (cost budgets), **semi-MDPs** (variable action durations; options, [[Hierarchical RL and Options]]), continuous state/action spaces, multi-agent Markov games ([[Multi-Agent RL]]), contextual bandits ($\gamma=0$, no state transition influence; [[Multi-armed and Contextual Bandits]]).

## Modeling pitfalls
State must contain what is needed to predict the future (frame stacking, history), otherwise the Markov assumption fails; time-limit truncation vs true termination must be handled correctly in bootstrapping ([[RL Failure Modes and Debugging]]); reward design determines behavior ([[Reward Shaping and Specification]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Non-stationary dynamics from the agent's view | Hidden state | Add history, recurrent policy |
| Agent exploits time limit | Truncation treated as terminal | Distinguish truncation |
| Myopic behavior | Small $\gamma$ | Larger $\gamma$ |

## Links
Related: [[Dynamic Programming]], [[Hidden Markov Models]].
