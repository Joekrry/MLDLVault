---
tags: [trustworthy-ml, interpretability, mechanistic]
status: complete
---

# Mechanistic Interpretability

Reverse-engineer neural networks into human-understandable algorithms: identify **features** (what is represented) and **circuits** (subnetworks implementing computations), supported by causal interventions rather than correlational attribution.

## Concepts
- **Features and the linear representation hypothesis:** concepts correspond to directions in activation space; residual stream as a shared communication channel in transformers.
- **Circuits** (Olah et al. 2020 for vision; Elhage et al. 2021 transformer circuits): e.g. **induction heads** (a previous-token head plus a head that attends to the token after earlier occurrences of the current token) implementing in-context copying ([[Prompting and In-Context Learning]]); indirect-object-identification circuit in GPT-2 small; modular-addition networks implementing Fourier-feature algorithms (Nanda et al. 2023, "grokking" analysis).
- **Superposition** (Elhage et al. 2022): networks represent more features than dimensions by storing them as nearly orthogonal directions, exploiting feature sparsity (cf. Johnson-Lindenstrauss, [[Random Projections and Johnson-Lindenstrauss]]); neurons become **polysemantic**.
- **Sparse autoencoders (SAEs):** train an overcomplete autoencoder on activations with an L1 (or top-$k$) sparsity penalty to decompose activations into sparse, more monosemantic features (Bricken et al. 2023; Cunningham et al. 2023); scaled to large models (Templeton et al. 2024) ([[Autoencoders]], [[Sparse Coding and Dictionary Learning]]). Issues: reconstruction vs sparsity trade-off, feature splitting/absorption, dead latents, whether discovered features are the model's "true" units, evaluation by downstream loss recovered.

## Methods
**Activation patching / causal tracing** (replace activations from a corrupted run with clean ones and measure effect), path patching, ablation (zero/mean), logit lens/tuned lens (decode intermediate residual states), probing ([[Representation Probing]]), steering vectors (add a feature direction to change behavior), automated circuit discovery (ACDC), attribution patching.

## Limits
Mostly small models and narrow behaviors; faithful, complete circuit explanations are hard to verify; scalability; interpretability illusions (patching results sensitive to corruption method); relation to safety goals (detecting deception) is aspirational ([[AI Safety and Alignment Basics]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Circuit story not causal | Correlational evidence only | Intervention tests | Patching/ablation |
| SAE features not interpretable | Dictionary size/sparsity | Human/auto evaluation | Tune SAE |
| Ablation effects vanish | Redundancy/backup circuits | Multiple ablations | Path-level analysis |

## Links
Related: [[Interpretability Overview]], [[Attention as Explanation Debate]].
