---
tags: [nlp, pretraining]
status: complete
---

# Pretraining Objectives

| Objective | Description | Models |
|---|---|---|
| Next-token (causal LM) | $\sum_t\ln p(x_t\mid x_{<t})$ | GPT family, LLaMA ([[Decoder-only Transformers]]) |
| Masked LM | Predict masked tokens from bidirectional context | BERT, RoBERTa ([[Masked Language Modeling and BERT]]) |
| Span corruption | Replace spans with sentinel tokens; decoder generates the spans | T5 |
| Denoising seq2seq | Corrupt text (masking, deletion, shuffling), reconstruct | BART |
| Prefix LM | Bidirectional attention over a prefix, causal over the rest | UniLM, PaLM variants |
| Replaced-token detection | Discriminate replaced tokens | ELECTRA |
| Contrastive / retrieval | InfoNCE on pairs | Sentence embedding models ([[Ranking and Metric Learning Losses]]) |
| Fill-in-the-middle | Rearrange so the model learns infilling with causal training | Code models |
| Multi-token prediction | Predict several future tokens per position | Efficiency/quality aid |

## Considerations
- **Signal per token:** causal LM gives a loss at every position; MLM only at masked positions.
- **Generation vs understanding:** objective must match downstream use (generation needs autoregressive structure; classification/embeddings benefit from bidirectionality). Wang et al. (2022) find that at scale, decoder-only causal LM with prompting performs best zero-shot while encoder-decoder with multitask finetuning excels after instruction tuning.
- **Data mixture and quality** often matter more than the choice among reasonable objectives: deduplication, filtering, domain mix, curriculum ([[Scaling Laws]]).
- Emergent abilities depend on objective and scale ([[Emergent Abilities and Their Critiques]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Strong NLU, weak generation | MLM-only model | Task fit | Autoregressive model |
| Memorization of repeated data | Duplicates | Dedup stats | Deduplicate |
| Mismatch with downstream format | Objective/format | Eval | Instruction tuning |

## Links
Related: [[Language Modeling]], [[Fine-tuning and Instruction Tuning]].
