---
tags: [probabilistic-models, graphical-models, undirected]
status: complete
---

# Markov Random Fields

## Definition
An undirected graph $G$ with potentials $\psi_C(x_C)\ge0$ on cliques; the **Gibbs distribution** is $p(x)=\frac1Z\prod_C\psi_C(x_C)$, with partition function $Z=\sum_x\prod\psi_C$ (generally intractable). Equivalently energy form $p(x)=\frac1Ze^{-E(x)}$, $E=\sum_C\phi_C$ ([[Exponential Family]], [[Maximum Entropy Principle]]).

## Markov properties and Hammersley-Clifford
Pairwise, local and global Markov properties: $x_A\perp x_B\mid x_S$ if $S$ separates $A$ and $B$ in the graph. **Hammersley-Clifford theorem:** for strictly positive distributions, the Markov property (with respect to $G$) holds iff the distribution factorizes over the cliques of $G$ (Gibbs form). Positivity is needed.

## Directed vs undirected
Undirected models express symmetric dependencies (images, spatial data, social ties); some independence structures are representable by only one family. Moralization converts a Bayesian network into an MRF by marrying parents ([[Bayesian Networks]]).

## Examples
- **Ising model:** binary spins with $E=-\sum_{ij}J_{ij}x_ix_j-\sum h_ix_i$.
- **Gaussian MRF:** precision matrix sparsity encodes edges ([[Multivariate Gaussian]]).
- **Conditional random fields:** discriminative MRF over outputs ([[Structured Prediction]]).
- **Restricted Boltzmann machines:** bipartite MRFs with hidden units.

## Learning and inference
Maximum likelihood gradient: $\nabla_\theta\ln p=\mathbb E_{\text{data}}[\phi]-\mathbb E_{p_\theta}[\phi]$ (data minus model expectation), where the model term requires inference or sampling (contrastive divergence, MCMC, pseudo-likelihood) ([[MCMC]]). Exact inference by junction tree for low treewidth; otherwise loopy BP, mean field ([[Factor Graphs and Belief Propagation]], [[Variational Inference]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Intractable $Z$ | Graph size | Approximate, pseudo-likelihood |
| Noisy gradient estimate | Short MCMC chains | Longer chains, persistent chains |
| Phase transitions (Ising) | Strong couplings | Sampling slow, careful |

## Links
Related: [[Hidden Markov Models]], [[Energy-Based Models]].
