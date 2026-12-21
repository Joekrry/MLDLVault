---
tags: [learning-theory, inductive-bias]
status: complete
---

# No Free Lunch Theorem

## Statement
Wolpert (1996): averaged uniformly over all possible target functions (all labelings of a finite domain), every learning algorithm has the same expected off-training-set error. In the standard formal version (Shalev-Shwartz and Ben-David, Theorem 5.1): for any learner and any training size $n<\lvert\mathcal X\rvert/2$, there exists a distribution and a target function for which the learner fails (error $\ge1/8$ with probability $\ge1/7$) while another learner (or the target being in a restricted class) succeeds.

## Meaning
No algorithm is universally best; success requires assumptions about the world, called **inductive bias** ([[Inductive Bias and Occam Razor]]). Learning without restrictions on $\mathcal H$ is impossible with finite data: the class of all functions has infinite VC dimension ([[VC Dimension]]).

## What it does not say
It does not say all algorithms perform equally on real problems; real tasks are not uniformly distributed over all functions: they have structure (smoothness, locality, compositionality, low complexity). The theorem motivates choosing models per domain and justifies benchmarking on relevant tasks, not claiming universal superiority ([[Baselines and Human-Level Performance]]).

## Related: Ugly Duckling and Occam
Without a notion of similarity or simplicity, any two objects are equally similar; "simple" functions are preferred only relative to a chosen description language ([[Minimum Description Length and Compression]]).

## Links
Related: [[PAC Learning]], [[Supervised Learning Formalism]].
