---
tags: [nlp, tasks, metrics]
status: complete
---

# Classic NLP Tasks and Metrics

| Task | Description | Metrics |
|---|---|---|
| Text classification / sentiment | Label documents | Accuracy, macro-$F_1$ ([[Classification Metrics]], [[Multi-class Averaging]]) |
| Named entity recognition | Tag spans (BIO scheme) | Entity-level (exact span match) precision/recall/$F_1$ (seqeval); token-level overstates |
| POS tagging, parsing | Syntax | Accuracy; UAS/LAS for dependency parsing |
| Machine translation | Source to target | BLEU, chrF, COMET, human evaluation |
| Summarization | Condense text | ROUGE, BERTScore, factual consistency, human |
| Question answering | Extractive span (SQuAD) or generative | Exact match, token-$F_1$ |
| Natural language inference | Entailment/neutral/contradiction | Accuracy |
| Semantic similarity/retrieval | Embedding quality | Spearman correlation, recall@$k$ ([[Ranking Metrics]]) |
| Coreference, relation extraction, entity linking | Structure | MUC/B³/CEAF, $F_1$ |

## Metrics in detail
- **BLEU:** geometric mean of modified $n$-gram precisions ($n=1..4$) times a brevity penalty $\min(1,e^{1-r/c})$; corpus-level; insensitive to meaning, requires fixed tokenization (use SacreBLEU for reproducibility); poor at sentence level.
- **ROUGE-N/L:** $n$-gram or longest-common-subsequence recall (and $F$) against references; favors extractive overlap; weak correlation with factuality.
- **Embedding-based:** BERTScore (token-level cosine matching), COMET/BLEURT (learned metrics trained on human judgments) correlate better with humans.
- Reference-based metrics penalize valid paraphrases; use multiple references and human or LLM judges for generation ([[LLM Evaluation]], [[Evaluating Generative Models]]).

## Pitfalls
Benchmarks saturated by pretrained models; annotation artifacts and shortcut learning (hypothesis-only NLI baselines succeed; [[Spurious Correlations and Shortcut Learning]]); label errors; evaluation granularity (span vs token); domain shift ([[Distribution Shift Detection]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| High BLEU, bad translations | Metric limits | Human/COMET check | Add learned metrics |
| Inflated NER $F_1$ | Token-level scoring | Span-level re-eval | Entity-level metric |
| Metric not reproducible | Tokenization differences | Signature | SacreBLEU signature |

## Links
Related: [[Sequence-to-Sequence Models]], [[Masked Language Modeling and BERT]].
