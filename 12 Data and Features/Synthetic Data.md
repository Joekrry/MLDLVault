---
tags: [data, synthetic, generation]
status: complete
---

# Synthetic Data

## Methods
| Method | Description |
|---|---|
| **Simulation/physics-based** | Game engines, physical simulators, domain randomization for robotics/vision ([[RL Failure Modes and Debugging]] sim-to-real) |
| **Rule/template-based** | Programmatic generation, grammars, procedural data |
| **Statistical/tabular** | Copulas, Bayesian networks, CTGAN/TVAE, diffusion for tabular ([[Copulas and Dependence]], [[Bayesian Networks]]) |
| **Generative models** | GANs, VAEs, diffusion for images/audio ([[Diffusion Models]], [[Generative Adversarial Networks]]) |
| **LLM-generated** | Self-instruct, distillation from stronger models, synthetic reasoning traces, paraphrases ([[Fine-tuning and Instruction Tuning]]) |
| **Augmentation** | Transformations of real data ([[Data Augmentation]]) |
| **Resampling-based** | SMOTE ([[Handling Class Imbalance]]) |

## Uses
Augment scarce or imbalanced classes, create labeled data for rare/dangerous scenarios, privacy-preserving data sharing, testing pipelines, cold-start, pretraining on procedurally generated tasks.

## Risks
- **Fidelity gaps:** synthetic distribution differs from real (sim-to-real gap); models learn simulator artifacts ([[Spurious Correlations and Shortcut Learning]]).
- **Model collapse:** training generative models recursively on their own outputs loses tails and diversity (Shumailov et al. 2024); mix real data.
- **Inherited errors/bias** from the generator; hallucinated "facts" labeled as truth.
- **Privacy:** generators can memorize and leak training records; differential privacy needed for guarantees ([[Differential Privacy]]).
- **Evaluation contamination:** synthetic test data generated from the same model family.
- **Leakage:** generator fit on test data ([[Data Leakage]]).
- Licensing/terms of use for model-generated data.

## Validation
Evaluate on **real** held-out data ("train on synthetic, test on real"); compare marginal and joint statistics, downstream utility, nearest-neighbor privacy checks; use human review for quality; ablate the synthetic fraction.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Gains on synthetic test, not real | Distribution gap | Real validation |
| Diversity shrinks over generations | Model collapse | Keep real data, filter |
| Leaks real records | Memorization | Privacy tests, DP |

## Links
Related: [[Dataset Documentation and Versioning]], [[Data Collection and Sampling Bias]].
