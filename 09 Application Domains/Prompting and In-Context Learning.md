---
tags: [nlp, prompting, llm]
status: complete
---

# Prompting and In-Context Learning

## In-context learning (ICL)
Large language models can perform new tasks from instructions and examples in the prompt without weight updates (Brown et al. 2020, GPT-3): zero-shot (instruction only), few-shot (demonstrations $(x_i,y_i)$ then query). Performance improves with scale and number of examples (to a point) and is sensitive to **example selection and order** (recency bias), prompt wording, label balance, and formatting ([[Decoder-only Transformers]]).

## What do demonstrations do?
Min et al. (2022) found that ground-truth labels matter less than the label space, input distribution and format: demonstrations mainly specify the task format. Mechanistic accounts: **induction heads** (attention heads that copy patterns $[A][B]\ldots[A]\to[B]$) correlate with ICL emergence (Olsson et al. 2022); transformers can implement gradient-descent-like or Bayesian-inference-like updates in context in stylized settings (von Oswald et al. 2023; Xie et al. 2022 implicit Bayesian inference). Evidence is partial and model-specific.

## Prompt engineering
Clear instructions, role/context, output format constraints (JSON schema), delimiters, decomposition into steps, self-consistency, retrieval of relevant examples (kNN demonstrations), system prompts and chat templates. Automatic prompt optimization (search, gradient-free) and soft prompts ([[Parameter-Efficient Fine-Tuning]]). **Instruction-tuned models** need less demonstration engineering ([[Fine-tuning and Instruction Tuning]]).

## Limitations
Brittle to paraphrase; context-length cost; position biases ("lost in the middle", [[Long Context Methods]]); contamination makes few-shot benchmark gains hard to interpret ([[LLM Evaluation]]); prompt injection when untrusted text enters the prompt ([[Tool Use and Agents]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Performance varies with example order | Recency/majority bias | Permute examples | Calibrate, ensemble orders |
| Ignores format | Weak instruction following | Output parse rate | Constrained decoding, fine-tune |
| Copies demonstration answers | Surface similarity | Error analysis | Diverse examples |

## Links
Related: [[Chain-of-Thought and Reasoning Models]], [[Emergent Abilities and Their Critiques]].
