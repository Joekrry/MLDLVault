---
tags: [diagnostics, initialization]
status: complete
---

# Initialization Diagnosis

## Initial loss check
Before training, the loss should match the value implied by a chance-level or uninformative output ([[Training Debugging Playbook]]): $\ln C$ for $C$-class cross-entropy with near-zero logits (2.303 for 10 classes), $\ln2$ for balanced binary cross-entropy, approximately $\operatorname{Var}(y)$ or $\mathbb E[y^2]$ for regression with standardized targets, plus regularization terms. Deviations:
| Observed initial loss | Likely cause |
|---|---|
| Much larger than $\ln C$ | Output layer too large (large logits), softmax applied twice, wrong labels, wrong loss reduction |
| Exactly $\ln C$ for all inputs, never moves | Inputs not reaching the output, dead network |
| NaN | Overflow, bad data |
| Much smaller | Label leakage, trivial task, wrong labels shape |

## Activation statistics at initialization
Forward one batch and log mean and standard deviation of activations per layer: with proper scaling ([[Weight Initialization]]) they stay roughly constant across depth (std near 1 after normalization, or stable for He init with ReLU). **Vanishing** (std shrinking toward 0) or **exploding** (growing) with depth indicates wrong gain; a final-layer scale that is too large causes confident wrong predictions at step 0. Gradient statistics per layer should be similar in order across depth ([[Gradient Pathology Diagnosis]], [[Activation and Gradient Monitoring]]).

## Other checks
- Weights not identical (symmetry breaking); biases sensible (zero, or $\ln$ prior for output biases in imbalanced classification so the initial loss equals the entropy of class priors).
- Residual-branch scaling (zero-init last layer or scaled residuals) for deep networks ([[Residual Connections]]).
- Embedding and output-layer scales in transformers (std ~0.02), tied weights; parameter counts match expectation.
- Input normalization (mean 0, std 1) consistent with init assumptions.

## Remedies
Use framework defaults suited to the activation (He for ReLU, Xavier for tanh); rescale the last layer by 0.1 or zero it; add normalization; set output bias to class log-priors; verify with a few-step overfit test.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| High initial loss, slow start | Large output scale | Scale down last layer |
| Layers' activations decay | Under-scaled init | Gain/He init |
| Training unstable at start | Over-scaled init, no warmup | Smaller init, warmup |

## Links
Related: [[Loss Not Decreasing]], [[Vanishing and Exploding Gradients]].
