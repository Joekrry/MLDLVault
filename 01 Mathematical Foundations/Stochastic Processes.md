---
tags: [probability, markov, processes]
status: complete
---

# Stochastic Processes

A stochastic process is a collection $\{X_t\}$ indexed by time.

## Markov chains
$P(X_{t+1}\mid X_{1:t})=P(X_{t+1}\mid X_t)$, with transition matrix $P_{ij}=P(X_{t+1}=j\mid X_t=i)$ (rows sum to 1). Distribution evolves as $\pi_{t+1}=\pi_tP$. A **stationary distribution** satisfies $\pi=\pi P$ (left eigenvector with eigenvalue 1). An irreducible, aperiodic finite chain has a unique stationary distribution and converges to it from any start; convergence rate is governed by the second largest eigenvalue modulus (spectral gap). **Detailed balance** $\pi_iP_{ij}=\pi_jP_{ji}$ implies stationarity and underlies MCMC design ([[Markov Chain Monte Carlo]]).

## Random walks and Brownian motion
Simple random walk: sum of i.i.d. $\pm1$ steps, variance $\propto t$. Scaling limit is Brownian motion $W_t$: continuous paths, independent Gaussian increments $W_t-W_s\sim\mathcal N(0,t-s)$. Stochastic differential equations $dX=f\,dt+g\,dW$ describe diffusion ([[Diffusion Models]]); Langevin dynamics with drift $\nabla\log p$ has stationary distribution $p$.

## Other processes
Poisson process (counts with exponential inter-arrival times), Gaussian processes (finite marginals Gaussian; [[Gaussian Processes]]), martingales.

## Where used
MDPs and RL ([[Markov Decision Processes]]), HMMs, language models over tokens, SGD as a Markov chain, PageRank ([[Graph Linear Algebra]]).

## Pitfalls
The Markov property depends on the state definition (history can be folded in); non-ergodic or periodic chains do not converge; mixing times can be exponentially long (multimodal targets).

## Links
Related: [[Sampling Methods]], [[Differential Equations Basics]].
