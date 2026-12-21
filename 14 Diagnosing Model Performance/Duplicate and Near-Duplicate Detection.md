---
tags: [diagnostics, data, contamination]
status: complete
---

# Duplicate and Near-Duplicate Detection

## Why it matters
Exact or near-duplicates across train and validation/test splits inflate scores (memorization counts as generalization) and produce leakage ([[Leakage Detection]]). Duplicates within training data bias class priors and encourage memorization; large web corpora contain heavy duplication (deduplication improves language model quality and reduces memorization; Lee et al. 2022). Benchmark test sets can leak into pretraining ([[LLM Evaluation]], [[Benchmark Design and Test Set Reuse]]).

## Exact duplicates
Hash normalized content (text after whitespace/case normalization, image bytes or perceptual hash); group by hash; for tabular data compare feature tuples.

## Near-duplicates
| Domain | Method |
|---|---|
| Text | **MinHash + LSH** over word/character $n$-gram shingles: Jaccard similarity $\frac{\lvert A\cap B\rvert}{\lvert A\cup B\rvert}$ estimated by the fraction of matching minhash signatures; LSH buckets candidates in sublinear time; suffix-array substring matching for long shared spans; $n$-gram overlap (13-gram) for benchmark decontamination |
| Images | Perceptual hashes (pHash, dHash), embedding similarity (CNN/CLIP features with cosine threshold) via ANN search ([[k-Nearest Neighbors]]) |
| Tabular/records | Fuzzy matching, entity resolution on keys |
| General | Embedding-space nearest neighbors between test and train items; inspect top matches manually |

## Procedure
1. Deduplicate before splitting (or split by duplicate cluster/group) ([[Cross-Validation]]).
2. Check test-to-train nearest neighbor similarity; remove or flag test items above a threshold.
3. Quantify effect: report metrics on the deduplicated test subset.
4. For foundation models, decontaminate benchmarks against pretraining data.

## Pitfalls
Thresholds trade false merges vs missed duplicates; semantic near-duplicates (paraphrases, translations, augmentations of the same source) evade surface matching; multiple frames/crops from the same video or patient count as duplicates under group leakage.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Test accuracy collapses after dedup | Memorization inflated results | Compare dedup vs full | Report dedup numbers |
| Near-perfect nearest-neighbor accuracy | Duplicate-heavy data | NN similarity histogram | Group splits |

## Links
Related: [[Train-Test Mismatch]], [[Reproducibility and Seed Variance]].
