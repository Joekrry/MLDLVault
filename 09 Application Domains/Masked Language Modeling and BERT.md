---
tags: [nlp, pretraining, transformers]
status: complete
---

# Masked Language Modeling and BERT

## Objective
BERT (Devlin et al. 2019): a bidirectional transformer encoder pretrained by **masked language modeling**: select 15% of tokens; of those, replace with [MASK] 80% of the time, a random token 10%, keep 10% (reduces train/finetune mismatch); predict original tokens with cross-entropy over the masked positions only. Original also used next-sentence prediction (later shown unnecessary). Bidirectional context gives rich representations but no direct generation ([[Transformer Encoder-Decoder]]).

## Use
Fine-tune with a task head: [CLS] representation for classification, token representations for tagging/QA spans; produce contextual embeddings (unlike static [[Word Embeddings]]). Input: WordPiece tokens, segment and position embeddings, max length 512.

## Variants
| Model | Change |
|---|---|
| RoBERTa | More data/steps, dynamic masking, no NSP, larger batches |
| ALBERT | Parameter sharing, factorized embeddings |
| DistilBERT | Knowledge distillation ([[Model Compression]]) |
| ELECTRA | Replaced-token detection: a generator replaces tokens, discriminator classifies each token as original/replaced; sample-efficient since every position gets a loss |
| DeBERTa | Disentangled content/position attention |
| SpanBERT | Mask contiguous spans |

## Limitations
Only ~15% of tokens provide a learning signal per sequence (less sample-efficient than causal LM per token); [MASK] mismatch; masked tokens predicted independently given context; no natural generation; largely superseded for generation by decoder-only models but still strong for embeddings/classification at small scale.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Fine-tuning unstable on small data | Seed sensitivity | Variance over seeds ([[Reproducibility and Seed Variance]]) | Warmup, lower LR, more seeds |
| Truncated long documents | 512 limit | Length stats | Chunking, long-context encoders |
| Domain gap | General pretraining | Domain perplexity | Continued pretraining |

## Links
Related: [[Pretraining Objectives]], [[Language Modeling]].
