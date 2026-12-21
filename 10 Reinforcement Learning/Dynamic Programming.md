---
tags: [reinforcement-learning, dynamic-programming, planning]
status: complete
---

# Dynamic Programming

Planning in an MDP with **known** dynamics $P,R$ ([[Markov Decision Processes]]); requires $O(\lvert\mathcal S\rvert^2\lvert\mathcal A\rvert)$ per sweep for tabular problems.

## Policy evaluation
Iterate $V_{k+1}(s)=\sum_a\pi(a\mid s)[R+\gamma\sum_{s'}PV_k(s')]$ to the fixed point (contraction, [[Bellman Equations]]); or solve the linear system directly ($O(\lvert\mathcal S\rvert^3)$).

## Policy iteration
Alternate (1) **evaluation** of the current policy $V^{\pi_k}$, (2) **improvement** $\pi_{k+1}(s)=\arg\max_a Q^{\pi_k}(s,a)$. **Policy improvement theorem:** the greedy policy w.r.t. $Q^\pi$ satisfies $V^{\pi'}\ge V^\pi$; strictly better unless $\pi$ is optimal. Finite MDPs: converges in finitely many iterations (often few, e.g. tens). Equivalent to Newton's method on the Bellman equation (Puterman).

## Value iteration
Directly apply the optimality backup $V_{k+1}=\mathcal TV_k$ and extract the greedy policy at the end; geometric convergence at rate $\gamma$; stopping rule $\lVert V_{k+1}-V_k\rVert<\varepsilon\frac{1-\gamma}{2\gamma}$ guarantees $\varepsilon$-optimal values. Cheaper per sweep (no inner evaluation) but more sweeps.

## Variants
Modified policy iteration (truncated evaluation), asynchronous DP (update states in any order, prioritized sweeping), generalized policy iteration (GPI: interleaving evaluation and improvement in any granularity; the template for most RL algorithms, [[Actor-Critic Methods]]). Linear programming formulation. Approximate DP uses function approximation ([[Function Approximation and the Deadly Triad]]).

## Limits
Needs a model; suffers the curse of dimensionality in state space ([[Curse of Dimensionality]]); model errors propagate ([[Model-Based RL]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Slow convergence | $\gamma$ near 1 | Policy iteration, more efficient solvers |
| Policy oscillates between ties | Argmax ties | Deterministic tie-breaking |
| Memory blow-up | Large state space | Function approximation, sampling |

## Links
Related: [[Monte Carlo Methods in RL]], [[Temporal Difference Learning]].
