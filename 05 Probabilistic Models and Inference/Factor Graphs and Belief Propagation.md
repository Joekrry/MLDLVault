---
tags: [probabilistic-models, inference, message-passing]
status: complete
---

# Factor Graphs and Belief Propagation

## Factor graphs
A bipartite graph with variable nodes and factor nodes representing $p(x)=\frac1Z\prod_af_a(x_{N(a)})$; unifies directed and undirected models ([[Bayesian Networks]], [[Markov Random Fields]]).

## Sum-product algorithm
On a **tree**, compute all marginals exactly by message passing:
- Variable to factor: $\mu_{x\to f}(x)=\prod_{g\in N(x)\setminus f}\mu_{g\to x}(x)$.
- Factor to variable: $\mu_{f\to x}(x)=\sum_{x_{N(f)\setminus x}}f(x_{N(f)})\prod_{y\in N(f)\setminus x}\mu_{y\to f}(y)$.
Marginal $p(x)\propto\prod_{f\in N(x)}\mu_{f\to x}(x)$. Two sweeps (leaves to root and back) compute every marginal in time linear in the number of nodes (times the cost of local sums). It exploits the distributive law to push sums inside products. **Max-product** replaces sums by maxima, giving MAP configurations (Viterbi for chains, [[Hidden Markov Models]]).

## Junction tree
For graphs with cycles, triangulate and form a tree of cliques; exact inference with cost exponential in the **treewidth** (largest clique size minus one).

## Loopy belief propagation
Apply the message updates on graphs with cycles, iterating until convergence. Often gives good approximate marginals (turbo/LDPC decoding is an instance), but may oscillate or fail to converge; fixed points correspond to stationary points of the Bethe free energy (Yedidia et al. 2005). Damping helps; no general accuracy guarantee.

## Failure modes and diagnostics
| Symptom | Likely cause | Fix |
|---|---|---|
| Messages underflow | Products of small probabilities | Normalize messages, log domain ([[Numerical Stability Tricks]]) |
| Loopy BP oscillates | Strong loops/couplings | Damping, scheduling, other approximations |
| Exact inference blows up | High treewidth | Approximate ([[Variational Inference]]) |

## Links
Related: [[Kalman Filter and State-Space Models]], [[Expectation Maximization]].
