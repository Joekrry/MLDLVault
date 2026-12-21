---
tags: [nlp, evaluation, llm]
status: complete
---

# LLM Evaluation

## Benchmark types
- **Knowledge/reasoning multiple choice:** MMLU, ARC, HellaSwag, GPQA; scored by accuracy or log-likelihood of options (sensitive to prompt format and option order).
- **Generation with checkable answers:** GSM8K, MATH (exact answer), HumanEval/MBPP/SWE-bench (unit tests; pass@k), IFEval (verifiable instruction constraints).
- **Open-ended quality:** pairwise human preference (Chatbot Arena Elo via Bradley-Terry), MT-Bench, AlpacaEval.
- Long-context, tool-use/agent (task completion), safety/red-teaming, multilingual suites.
**pass@k:** probability at least one of $k$ samples is correct; unbiased estimator $1-\binom{n-c}{k}/\binom nk$ from $n$ samples with $c$ correct (Chen et al. 2021).

## LLM-as-judge
A strong model scores or compares outputs. Convenient and correlates with humans (MT-Bench ~80% agreement), but biases: **position bias**, **verbosity/length bias**, **self-preference**, style sensitivity, weakness on factual/mathematical verification. Mitigate: swap positions, rubrics, reference answers, multiple judges, calibration against human labels ([[Statistical Comparison of Models]], [[Confidence Intervals for Metrics]]).

## Contamination and saturation
Test data leaking into pretraining inflates scores (n-gram overlap checks, canary strings, held-out/dynamic benchmarks like LiveCodeBench) ([[Benchmark Design and Test Set Reuse]]). Saturated benchmarks stop discriminating; label errors in MMLU and others; prompt sensitivity (different harness settings change scores by several points) so reproduce with a stated protocol.

## Good practice
Fix prompt templates and sampling settings, report variance across seeds/samples, include task-specific and held-out private evals, evaluate calibration and abstention, measure cost/latency ([[Goodhart Law and Metric Gaming]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Score changes with option order | Position bias | Shuffle options | Debias, average |
| Judge prefers longer answers | Length bias | Control length | Length-controlled win rate |
| Too-good scores | Contamination | Overlap search | New/held-out data |

## Links
Related: [[Emergent Abilities and Their Critiques]], [[Evaluating Generative Models]].
