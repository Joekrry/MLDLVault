---
tags: [nlp, tokenization]
status: complete
---

# Text Preprocessing and Tokenization

## Why subwords
Word-level vocabularies are huge and cannot handle unseen words; character-level sequences are long. **Subword** tokenizers learn a vocabulary of frequent pieces so rare words decompose into known parts.

## Algorithms
| Method | Procedure |
|---|---|
| **BPE** (Sennrich et al. 2016) | Start from characters (or bytes); repeatedly merge the most frequent adjacent pair until vocabulary size $V$ is reached; encode by applying merges in learned order |
| **WordPiece** (BERT) | Like BPE but chooses merges maximizing training-data likelihood (score $\frac{\text{freq}(ab)}{\text{freq}(a)\text{freq}(b)}$); continuation pieces marked `##` |
| **Unigram LM** (Kudo 2018; SentencePiece) | Start with a large vocabulary; iteratively prune tokens that least reduce corpus likelihood; probabilistic segmentation allows sampling alternatives (subword regularization) |
| **Byte-level BPE** (GPT-2) | Operate on UTF-8 bytes: no unknown tokens, any text representable; multilingual text can cost many tokens |
SentencePiece treats text as a raw stream (spaces as a symbol), so it needs no language-specific pre-tokenization.

## Practical issues
- Vocabulary size trades sequence length against embedding/softmax cost and rare-token undertraining (typical 32k–256k) ([[Capacity and Parameter Counting]]).
- Normalization (Unicode NFKC, lowercasing, whitespace), special tokens (BOS, EOS, PAD, UNK, chat templates), digit and code handling.
- **Tokenization artifacts:** non-English text and rare scripts use more tokens (cost and context disparities); numbers split inconsistently (hurts arithmetic); glitch tokens that were in the vocabulary but rare in training; whitespace/casing variants of the same word; prompt boundary effects.
- Train/serve skew if tokenizers or normalization differ ([[Train-Test Mismatch]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Many UNK/garbled outputs | Vocabulary lacks coverage | UNK rate | Byte fallback |
| Context fills fast for some languages | Token inefficiency | Tokens per word per language | Balanced vocab training |
| Model fails on spelling/arithmetic | Subword splitting | Token boundaries | Character-aware inputs, tools |

## Links
Related: [[Word Embeddings]], [[Language Modeling]].
