---
tags: [nlp, retrieval, llm]
status: complete
---

# Retrieval-Augmented Generation

## Idea
Condition generation on documents retrieved from an external corpus, reducing reliance on parametric memory: fresher knowledge, citations, domain data without retraining (Lewis et al. 2020).

## Pipeline
1. **Indexing:** split documents into chunks, embed with a text-embedding model (contrastively trained, [[Ranking and Metric Learning Losses]]), store in a vector index (HNSW, IVF-PQ approximate nearest neighbors; [[k-Nearest Neighbors]]).
2. **Retrieval:** embed the query, retrieve top-$k$ chunks (dense), optionally combined with lexical BM25 (**hybrid**), then **rerank** with a cross-encoder.
3. **Generation:** place retrieved passages in the prompt; instruct the model to answer from them and cite.
Variants: query rewriting/expansion (HyDE), multi-hop/iterative retrieval, retrieval inside the model (RETRO, kNN-LM), trained retriever+generator (REALM, Atlas), agentic search ([[Tool Use and Agents]]).

## Design choices
Chunk size and overlap (small: precise but lose context; large: dilute), metadata filtering, embedding model and dimension, $k$ (recall vs distraction and cost), context ordering ("lost in the middle", [[Long Context Methods]]), freshness/updates.

## Evaluation
Separate retrieval (recall@$k$, MRR, NDCG; [[Ranking Metrics]]) from generation (faithfulness to context, answer correctness, citation precision) ([[LLM Evaluation]]). End-to-end metrics hide which stage failed.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Right answer not retrieved | Embedding/chunking mismatch, vocabulary gap | Recall@k with labeled queries | Hybrid search, rerank, better chunking |
| Model ignores/contradicts context | Weak grounding, parametric priors | Faithfulness eval | Prompting, fine-tuning, constrained citation |
| Distracting irrelevant chunks | $k$ too large, poor ranking | Precision@k | Reranker, lower $k$ |
| Stale or conflicting sources | Index hygiene | Source dates | Metadata, dedup |
| Prompt injection via documents | Untrusted retrieved text | Red-team | Sanitize, privilege separation |

## Links
Related: [[Hallucination and Factuality]], [[Embeddings and Representations]].
