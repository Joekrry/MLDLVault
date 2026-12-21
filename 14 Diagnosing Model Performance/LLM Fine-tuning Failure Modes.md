---
tags: [diagnostics, llm, fine-tuning, failure-modes]
status: complete
---

# LLM Fine-tuning Failure Modes

| Failure | Mechanism | Diagnosis | Mitigation |
|---|---|---|---|
| **Catastrophic forgetting** | Updates overwrite pretrained capabilities | General benchmarks before/after; perplexity on pretraining-like data | Lower LR, fewer epochs, PEFT, mix in general data, regularize toward base ([[Parameter-Efficient Fine-Tuning]], [[Continual Learning]]) |
| **Format collapse** | Model overfits to output template, ignores varied instructions, or emits template regardless of input | Prompt variations; output diversity | Diverse instruction data, template variation |
| **Overfitting small data** | Few examples, many epochs: memorization, loss near 0 | Validation loss rising while train falls | 1–3 epochs, early stopping, lower LR, data augmentation ([[Overfitting Playbook]]) |
| **Hallucination from new knowledge** | Fine-tuning on facts the model does not know teaches fabrication (Gekhman et al. 2024) | Compare accuracy on known vs unknown fact subsets | Filter unknown facts, use retrieval ([[Hallucination and Factuality]]) |
| **Chat template/tokenization mismatch** | Different special tokens/whitespace at train vs inference | Compare tokenization strings ([[Text Preprocessing and Tokenization]]) | Use identical templates |
| **Loss on prompt tokens** | Training on instructions rather than responses | Label masks | Mask prompt tokens |
| **Padding/EOS errors** | Missing EOS: model never stops; pad token trained | Generation length | Proper EOS and attention masks |
| **Length and style bias** | Annotator/synthetic-data verbosity, sycophancy | Response length distributions | Data curation, length-controlled eval ([[Reward Models and Preference Data]]) |
| **Reward hacking in RLHF/DPO** | Over-optimization of proxy | Human eval vs reward ([[RLHF]], [[Direct Preference Optimization and Variants]]) | KL penalty, early stop |
| **Safety regression** | Fine-tuning erodes refusals even on benign data (Qi et al. 2023) | Safety evaluations | Include safety data, monitor |
| **Contamination** | Test sets in fine-tuning data | Overlap analysis ([[LLM Evaluation]]) | Decontaminate |
| **LoRA capacity/rank limits** | Under-parameterized update | Train loss plateau vs full FT | Higher rank/modules |
| **Quantization mismatch (QLoRA)** | Merging adapters into quantized weights | Eval merged vs unmerged | Keep adapters separate or merge in high precision |
| **Instability** | LR too high, bf16 issues, long sequences | Loss spikes ([[Loss Spikes and Instability]]) | Lower LR, gradient clipping, warmup |
| **Evaluation mismatch** | Metrics don't reflect target behavior | Human review | Task-aligned evals |

## Diagnostic workflow
Evaluate base vs tuned on (a) target task, (b) general capability suite, (c) safety, (d) held-out formats; inspect failure samples; compare learning-rate and epoch settings; verify data pipeline (templates, masks, dedup) before changing algorithms.

## Links
Related: [[Fine-tuning and Instruction Tuning]], [[Decoder-only Transformers]].
