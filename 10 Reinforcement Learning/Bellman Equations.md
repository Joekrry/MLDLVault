---
tags: [reinforcement-learning, bellman, theory]
status: complete
---

# Bellman Equations

## Expectation equations
Decompose the return recursively, $G_t=R_{t+1}+\gamma G_{t+1}$:
$$V^\pi(s)=\sum_a\pi(a\mid s)\Big[R(s,a)+\gamma\sum_{s'}P(s'\mid s,a)V^\pi(s')\Big],\qquad Q^\pi(s,a)=R(s,a)+\gamma\sum_{s'}P(s'\mid s,a)\sum_{a'}\pi(a'\mid s')Q^\pi(s',a').$$
In matrix form for fixed $\pi$: $V^\pi=r_\pi+\gamma P_\pi V^\pi$, so $V^\pi=(I-\gamma P_\pi)^{-1}r_\pi$ ([[Matrices and Linear Maps]]; invertible since $\gamma<1$ and $P_\pi$ stochastic).

## Optimality equations
$$V^*(s)=\max_a\Big[R(s,a)+\gamma\sum_{s'}P(s'\mid s,a)V^*(s')\Big],\qquad Q^*(s,a)=R(s,a)+\gamma\sum_{s'}P(s'\mid s,a)\max_{a'}Q^*(s',a').$$
The optimal policy is greedy w.r.t. $Q^*$: $\pi^*(s)=\arg\max_aQ^*(s,a)$. The max makes the system nonlinear.

## Contraction
Define the Bellman optimality operator $(\mathcal T V)(s)=\max_a[R+\gamma PV]$. In the sup-norm, $\lVert\mathcal TV-\mathcal TU\rVert_\infty\le\gamma\lVert V-U\rVert_\infty$: $\mathcal T$ is a **$\gamma$-contraction**. By Banach's fixed-point theorem it has a unique fixed point $V^*$ and iteration $V_{k+1}=\mathcal TV_k$ converges geometrically, $\lVert V_k-V^*\rVert_\infty\le\gamma^k\lVert V_0-V^*\rVert_\infty$ ([[Convergence Rates]]). Proof: $\lvert\max_af(a)-\max_ag(a)\rvert\le\max_a\lvert f(a)-g(a)\rvert$, and $P$ is non-expansive in sup norm. The same holds for $\mathcal T^\pi$ (policy evaluation).

## Implications
Foundation of dynamic programming ([[Dynamic Programming]]) and of sample-based methods that stochastically approximate the backup (TD, Q-learning; [[Temporal Difference Learning]], [[Q-Learning]]). With function approximation the projected Bellman operator need not be a contraction, breaking guarantees ([[Function Approximation and the Deadly Triad]]).

## Pitfalls
Optimal values are unique but optimal policies may not be (ties); discount and termination conventions change the fixed point; entropy-regularized RL has "soft" Bellman equations with log-sum-exp ([[DDPG TD3 and SAC]]).

## Links
Related: [[Markov Decision Processes]], [[Gradient Descent]] (contraction analogue).
