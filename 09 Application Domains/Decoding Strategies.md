---
tags: [nlp, decoding, inference]
status: complete
---

# Decoding Strategies

Given $p_\theta(x_t\mid x_{<t})$, choose tokens to generate text ([[Decoder-only Transformers]]).

## Deterministic
- **Greedy:** $\arg\max$ each step; fast, repetitive, can miss globally better sequences.
- **Beam search:** keep $B$ highest-probability partial sequences; finds higher-likelihood outputs; good for translation/summarization, but for open-ended generation yields bland, repetitive text ("likelihood trap", Holtzman et al. 2020); large beams favor short outputs without length normalization ([[Sequence-to-Sequence Models]]).

## Sampling
Sample $x_t\sim\tilde p$ with modified distribution:
- **Temperature** $T$: $p_i\propto\exp(z_i/T)$; $T<1$ sharpens, $T>1$ flattens, $T\to0$ greedy.
- **Top-$k$:** restrict to the $k$ most likely tokens.
- **Top-$p$ (nucleus):** smallest set with cumulative probability $\ge p$ (adaptive size; Holtzman et al. 2020).
- **Min-$p$**, typical sampling, $\eta$-sampling; repetition/presence/frequency penalties; **contrastive search**.
- **Constrained decoding:** grammar/JSON-schema masking of logits to guarantee structure ([[Tool Use and Agents]]).
Sampled text can drift into incoherence at high temperature; low temperature reduces diversity and factual variance but is not a fix for hallucination.

## Speculative decoding
(Leviathan et al. 2023; Chen et al. 2023.) A small draft model proposes $\gamma$ tokens; the large model verifies them in one parallel forward pass; accept the longest prefix consistent with the target distribution using a rejection-sampling rule that provably preserves the target model's output distribution; speedup 2–3× depending on acceptance rate. Variants: Medusa heads, lookahead decoding, EAGLE ([[KV Cache and Inference Optimization]]).

## Selecting
Tasks with a single correct answer (code, math, extraction): low temperature or greedy plus verifiers/self-consistency ([[Chain-of-Thought and Reasoning Models]]); creative tasks: moderate temperature with top-$p$.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Repetition loops | Greedy/beam | n-gram repeat rate | Sampling, penalties |
| Incoherent text | Temperature too high | Perplexity of samples | Lower $T$/top-$p$ |
| Truncated/short outputs | Beam length bias | Length stats | Length normalization |
| Non-reproducible results | Sampling, GPU nondeterminism | Seeds | Fix seed, greedy |

## Links
Related: [[Language Modeling]], [[Hallucination and Factuality]].
