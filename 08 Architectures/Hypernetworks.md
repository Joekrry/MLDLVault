---
tags: [architectures, meta-learning, parameter-generation]
status: complete
---

# Hypernetworks

## Idea
A **hypernetwork** $h_\psi$ outputs the weights of a target network $f_\theta$: $\theta=h_\psi(z)$, where $z$ is a context (task, layer index, input, noise) (Ha et al. 2017). The target's parameters become a learned function of lower-dimensional embeddings, enabling weight sharing, compression and conditioning.

## Uses
- **Weight compression/generation:** generate per-layer weights from layer embeddings (HyperNetworks for LSTMs); architecture-conditioned weight prediction for NAS ([[Neural Architecture Search]]).
- **Multi-task and meta-learning:** task embedding $\to$ weights, one hypernetwork serving many tasks ([[Meta-Learning]]); continual learning with task-conditioned weight generation ([[Continual Learning]]).
- **Implicit neural representations:** generate network weights for a scene/shape (fast adaptation), conditional neural fields.
- **Dynamic/input-conditioned models:** e.g. adaptive convolution kernels, low-rank adapters generated from context (LoRA-style hypernets), StyleGAN's mapping network modulating layers, **fast weights** (Schmidhuber 1992).
- Bayesian posteriors over weights via noise-to-weights hypernetworks.

## Challenges
Output dimension equals the target parameter count (huge), so generate chunks or low-rank factors; initialization is delicate because scale of generated weights depends on the hypernetwork's output scale (principled hypernet initialization needed, Chang et al. 2020); optimization can be harder than training the target directly; gains over plain conditioning (FiLM, concatenation) are task-dependent.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Generated weights wrong scale | Naive init | Activation stats of target | Hypernet-aware init |
| Underperforms conditioning | Overcomplication | Compare with FiLM/concat | Simplify |
| Memory-heavy | Large output | Parameter count | Low-rank/chunked generation |

## Links
Related: [[Weight Initialization]], [[Siamese and Prototypical Networks]].
