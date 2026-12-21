---
tags: [nlp, reasoning, test-time-compute]
status: complete
---

# Chain-of-Thought and Reasoning Models

## Chain-of-thought (CoT)
Eliciting intermediate reasoning steps before the answer (Wei et al. 2022): few-shot exemplars with worked solutions, or zero-shot "Let's think step by step" (Kojima et al. 2022). Improves multi-step arithmetic, logic and symbolic tasks in sufficiently large models; little or negative effect on small models and tasks not requiring multi-step reasoning. More generated tokens give more serial computation per answer, since each forward pass has bounded depth ([[Decoder-only Transformers]]).

## Faithfulness
Written reasoning does not necessarily reflect the computation producing the answer: models can be influenced by biases not mentioned in the CoT, and truncating or perturbing the chain may not change answers (Turpin et al. 2023; Lanham et al. 2023). Treat CoT as useful but not an exact explanation.

## Test-time compute
- **Self-consistency:** sample many chains, majority-vote the final answers (Wang et al. 2023).
- **Best-of-$n$ with a verifier / reward model:** outcome reward models score final answers; **process reward models** score each step (Lightman et al. 2023) ([[Reward Models and Preference Data]]).
- **Search:** tree/beam search over reasoning steps, MCTS-like methods.
- **Reasoning models** (OpenAI o1, DeepSeek-R1, etc.): trained with reinforcement learning on verifiable rewards (math answers, code tests), producing long internal chains with self-correction and backtracking; performance scales with thinking tokens at inference ([[RLHF]], [[Scaling Laws]]). Distilling reasoning traces into smaller models works well.

## Limits
Verification is easier than generation only when checkable; long chains can overthink, hallucinate steps, or reward-hack; cost scales with tokens; benchmark contamination ([[LLM Evaluation]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Plausible but wrong steps | Hallucinated intermediate facts | Step verification | PRM, tools |
| Answer ignores reasoning | Unfaithful CoT | Perturbation tests | Do not rely on CoT as explanation |
| Overthinking/cost | Unbounded generation | Token budget vs accuracy | Budget control |

## Links
Related: [[Prompting and In-Context Learning]], [[Tool Use and Agents]].
