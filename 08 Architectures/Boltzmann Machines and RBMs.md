---
tags: [architectures, energy-based, latent-variable]
status: complete
---

# Boltzmann Machines and RBMs

## Boltzmann machine
Stochastic binary units with energy $E(v,h)=-v^\top Wh-\ldots$ (plus couplings among visibles and hiddens), distribution $p(v,h)=e^{-E}/Z$ ([[Markov Random Fields]], [[Energy-Based Models]]). Learning rule: $\Delta W\propto\langle v h^\top\rangle_{data}-\langle vh^\top\rangle_{model}$ (positive minus negative phase); full connectivity makes inference and sampling intractable.

## Restricted Boltzmann machine
Bipartite: visible $v$ and hidden $h$ units, no within-layer connections. $E(v,h)=-a^\top v-b^\top h-v^\top Wh$. Conditionals factorize: $p(h_j=1\mid v)=\sigma(b_j+W_j^\top v)$, $p(v_i=1\mid h)=\sigma(a_i+W_{i\cdot}h)$, so block Gibbs sampling is cheap. Marginal over $h$ (free energy) is tractable up to $Z$.

## Training
Gradient of log-likelihood: data statistics minus model statistics. **Contrastive divergence** CD-$k$ (Hinton 2002): initialize Gibbs chain at the data, run $k$ steps (often $k=1$) to approximate the model term (biased); persistent CD keeps chains across updates. Monitoring: reconstruction error is a poor proxy; use AIS to estimate $Z$ ([[MCMC]], [[Monte Carlo Estimation]]).

## Deep belief networks and history
Stacked RBMs trained greedily layer by layer (Hinton, Osindero, Teh 2006) then fine-tuned; this revived deep learning before ReLU/initialization advances ([[Weight Initialization]]). Deep Boltzmann machines are undirected deep models. RBMs also used for collaborative filtering and quantum many-body wavefunction ansatz. Largely replaced by VAEs/GANs/diffusion for generation.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Poor samples | Short-run CD bias | Longer chains | PCD, more steps |
| Weights blow up | No regularization | Weight norms | L2, sparsity |
| Dead hidden units | Learning rate, init | Activation stats | Tune, sparsity target |

## Links
Related: [[Hopfield Networks and Associative Memory]], [[Autoencoders]].
