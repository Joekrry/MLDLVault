---
tags: [diagnostics, transformers, failure-modes]
status: complete
---

# Transformer Failure Modes

| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Loss spikes / divergence** | Growth of attention logits and output norms, Adam second-moment lag, large LR | Gradient norm, max attention logit, per-layer norms ([[Loss Spikes and Instability]]) | Lower LR/warmup, QK-norm, z-loss, $\beta_2=0.95$, clipping |
| **Attention entropy collapse** | Logits grow so softmax becomes one-hot (or too small, making attention uniform); also rank collapse of token representations | Attention entropy per head | QK-layernorm, logit soft-capping, $\sigma$Reparam |
| **Rank collapse** | In deep Post-LN or without residuals, repeated attention averages tokens toward one vector | Representation similarity across tokens | Residuals/Pre-LN ([[Pre-LN versus Post-LN]]) |
| **Post-LN instability** | Large gradients at output layers | Needs warmup | Pre-LN/DeepNorm |
| **Long-context degradation** | Positions beyond training length, "lost in the middle" | Perplexity vs position; needle/multi-hop tests ([[Long Context Methods]], [[Positional Encodings]]) | RoPE scaling, long-context training, retrieval |
| **Repetition/degeneration** | Decoding, induction heads copying | Repeat rate ([[Decoding Strategies]]) | Sampling, penalties |
| **Hallucination** | Likelihood objective, knowledge gaps ([[Hallucination and Factuality]]) | Factuality evals | Retrieval, tools, abstention |
| **Massive activations / attention sinks** | A few dimensions/tokens carry huge values; initial tokens receive disproportionate attention | Activation outliers | Quantization care, sink tokens ([[Floating Point Arithmetic]]) |
| **Quantization sensitivity** | Outlier features | Accuracy drop at INT8/INT4 | Outlier-aware quantization ([[Model Compression]]) |
| **Mixed-precision overflow** | Attention scores, logits | NaNs in FP16 | BF16, FP32 softmax ([[Mixed Precision Failures]]) |
| **Training-data memorization and contamination** | Duplicates | Extraction tests, dedup ([[Duplicate and Near-Duplicate Detection]]) | Deduplicate |
| **Poor length generalization** | Position encodings, algorithmic tasks | Test longer inputs | Relative encodings, scratchpads |
| **Small-data overfitting (ViT)** | Weak inductive bias | Learning curves | Pretraining, augmentation ([[Vision Transformers]]) |
| **MoE routing collapse** | Imbalanced experts | Expert load histograms ([[Mixture of Experts]]) | Balancing losses |

## Diagnostic workflow
Log attention entropy, logit magnitudes, residual-stream norms per layer, loss and gradient norm ([[Activation and Gradient Monitoring]]); reproduce at small scale; ablate suspected components.

## Links
Related: [[Decoder-only Transformers]], [[Attention Complexity and Efficient Attention]].
