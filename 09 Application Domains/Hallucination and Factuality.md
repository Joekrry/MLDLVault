---
tags: [nlp, llm, reliability]
status: complete
---

# Hallucination and Factuality

## Definition
Generated content that is fluent but unsupported by the input (**faithfulness/intrinsic**) or by true world facts (**factuality/extrinsic**).

## Causes
- **Training objective:** next-token likelihood rewards plausible continuations, not truth; the model cannot abstain unless trained to; calibration of confidence is imperfect ([[Calibration]]; Kalai and Vempala 2024 show calibrated models must hallucinate some facts; Kalai, Nachum, Vempala and Zhang 2025, "Why Language Models Hallucinate", argue that benchmark scoring which rewards guessing over abstaining sustains hallucination).
- **Knowledge gaps and long-tail facts:** rare entities seen few times in pretraining; outdated knowledge.
- **Data errors and conflicts** in the corpus; imitation of human falsehoods (TruthfulQA).
- **Fine-tuning on unfamiliar facts** teaches fabrication ([[Fine-tuning and Instruction Tuning]]).
- **Decoding randomness** and snowballing: early errors condition later text ([[Decoding Strategies]]); sycophancy toward user's stated beliefs.
- Retrieval failures or ignoring context ([[Retrieval-Augmented Generation]]).

## Mitigation
Retrieval grounding and citations; tool use (calculators, search, code execution; [[Tool Use and Agents]]); training for abstention ("I don't know") and calibrated uncertainty; preference/RL with factuality rewards; self-consistency and verification chains (Chain-of-Verification), sampling-based detectors (SelfCheckGPT: inconsistency across samples signals fabrication); constrained generation; post-hoc fact-checking with NLI; human review for high stakes.

## Measurement
Benchmarks: TruthfulQA, FActScore (atomic claim precision against a knowledge source), HaluEval, long-form factuality (SAFE); faithfulness metrics for summarization (QAFactEval, NLI-based). Automatic judges are imperfect ([[LLM Evaluation]]); report claim-level precision and abstention rate.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Confident wrong citations | Fabricated references | Verify sources | Retrieval, link checking |
| Hallucination rises after SFT | New-knowledge fine-tuning | Known vs unknown examples | Filter unknown facts |
| Detectors miss errors | Consistent wrong answers | Ground-truth eval | External verification |

## Links
Related: [[Overconfidence and OOD Behavior]], [[RLHF]].
