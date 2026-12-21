---
tags: [nlp, agents, llm]
status: complete
---

# Tool Use and Agents

## Tool use (function calling)
The model emits a structured call (JSON with function name and arguments) instead of free text; the host executes it (search, code interpreter, database, calculator, APIs) and returns results into the context; the model continues. Learned by fine-tuning on tool-use traces (Toolformer, Gorilla) and API-format training; constrained decoding enforces schemas ([[Decoding Strategies]]). Tools compensate for weaknesses: arithmetic, fresh facts, long-term state, verification ([[Hallucination and Factuality]]).

## Agent loops
Repeat: observe, reason/plan, act (tool call), observe result, until done. Patterns: **ReAct** (interleave reasoning "thoughts" with actions; Yao et al. 2023), plan-then-execute, reflection/self-critique (Reflexion), multi-agent debate, memory (scratchpads, vector stores, summaries; [[Retrieval-Augmented Generation]]), hierarchical subagents, computer-use agents operating GUIs. Training with RL on task success in environments ([[RLHF]], [[Chain-of-Thought and Reasoning Models]]).

## Reliability challenges
Compounding errors over long horizons (success rate $p^n$ per-step), poor planning/recovery, tool misuse, looping, context growth, evaluation difficulty (SWE-bench, WebArena, tau-bench; nondeterministic environments, partial credit) ([[LLM Evaluation]]).

## Safety and security
**Prompt injection:** instructions hidden in tool outputs or web pages hijack the agent; **excessive permissions** (agents with write/delete/payment access); data exfiltration; confused deputy. Mitigate: least privilege, confirmation for irreversible actions, separating trusted instructions from untrusted data, sandboxing, output filtering, audit logs, human-in-the-loop for high-impact steps.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Wrong/invalid tool arguments | Schema ambiguity | Parse errors | Schemas, constrained decoding, retries |
| Infinite loops | No termination criteria | Step counts | Budgets, loop detection |
| Hijacked by retrieved text | Prompt injection | Red-team | Isolation, confirmation |
| Cascading errors | Long horizon | Per-step success | Checkpoints, verification |

## Links
Related: [[Prompting and In-Context Learning]], [[RL Failure Modes and Debugging]].
