---
tags: [probabilistic-models, inference, variational]
status: complete
---

# Stochastic Variational Inference

## Scaling and black-box gradients
Classical CAVI passes over all data each update ([[Variational Inference]]). **Stochastic VI** (Hoffman et al. 2013) uses minibatches and natural-gradient steps on global variational parameters. **Black-box VI** estimates ELBO gradients by Monte Carlo for any model:
- **Score-function (REINFORCE) estimator:** $\nabla_\phi\mathbb E_{q_\phi}[f(z)]=\mathbb E[f(z)\nabla_\phi\ln q_\phi(z)]$; high variance, works for discrete $z$ (control variates/baselines, [[Monte Carlo Estimation]]).
- **Reparameterization trick:** $z=g_\phi(\epsilon,x)$ with $\epsilon\sim p(\epsilon)$ (e.g. $z=\mu+\sigma\epsilon$), so $\nabla_\phi\text{ELBO}=\mathbb E_\epsilon[\nabla_\phi(\ln p(x,z)-\ln q_\phi(z))]$, low variance, requires continuous differentiable $z$ ([[Sampling Methods]]).

## Amortized inference
Instead of optimizing separate $q_{\phi_i}$ per data point, learn an **inference network** (encoder) $q_\phi(z\mid x)$ mapping $x$ to variational parameters, shared across data (Kingma and Welling 2014; Rezende et al. 2014) ([[Variational Autoencoders]]). The VAE objective $\mathbb E_{q_\phi(z\mid x)}[\ln p_\theta(x\mid z)]-\mathrm{KL}(q_\phi(z\mid x)\Vert p(z))$ is trained jointly over $\theta,\phi$ by SGD. For a Gaussian $q$ and prior the KL has closed form ([[KL Divergence]]).

## Amortization gap
The encoder cannot match per-example optimum: the gap between amortized and per-datapoint optimized ELBO (Cremer et al. 2018). Mitigation: semi-amortized/iterative refinement, richer encoders, importance-weighted objectives.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| High-variance gradients | Score-function estimator | Gradient variance | Baselines, reparameterize, relax discrete |
| Posterior collapse | KL dominates, expressive decoder | Active units | KL annealing, free bits |
| Underfit posterior | Amortization gap | Compare to local optimization | Better encoder |

## Links
Related: [[Bayesian Neural Networks]], [[Backpropagation]].
