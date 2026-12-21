---
tags: [architectures, rnn, gradients]
status: complete
---

# Backpropagation Through Time

## Method
Unroll the RNN for $T$ steps into a feed-forward graph with tied weights and run [[Backpropagation]]. Gradient w.r.t. shared $W_{hh}$ sums contributions from all steps: $\frac{\partial\mathcal L}{\partial W_{hh}}=\sum_t\sum_{s\le t}\frac{\partial\mathcal L_t}{\partial h_t}\Big(\prod_{j=s+1}^t\frac{\partial h_j}{\partial h_{j-1}}\Big)\frac{\partial h_s}{\partial W_{hh}}$. The Jacobian factors $\frac{\partial h_j}{\partial h_{j-1}}=\operatorname{diag}(\phi'(a_j))W_{hh}$ multiply across time, making long-range gradients vanish or explode ([[Vanishing and Exploding Gradients]], [[Chain Rule and Computational Graphs]]).

## Truncated BPTT
For long sequences, memory ($O(T)$ stored activations) and compute are prohibitive. Split the sequence into chunks of length $K$: forward carries the hidden state across chunks (statefully), but gradients are propagated only within each chunk (detach the state at the boundary). Hyperparameter $K$ limits the temporal credit assignment horizon (dependencies longer than $K$ steps cannot be learned through gradients, though the state may still carry information) ([[Computational Graphs and Autodiff in Practice]]). Variants: $k_1$-forward, $k_2$-backward schemes; checkpointing (store subset, recompute, [[Gradient Checkpointing and Memory Accounting]]); real-time recurrent learning (online, $O(n^3)$ memory, rarely used); approximations like UORO.

## Practical notes
Clip gradient norms; batch sequences of similar length, mask padded positions; shuffle chunks carefully when state carries across batches; hidden-state reset policy at sequence boundaries.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Out of memory | Long unroll | Truncate, checkpoint |
| Cannot learn long dependencies | Truncation or vanishing | Longer $K$, gating, attention |
| State leakage across independent sequences | Not reset | Reset at boundaries |

## Links
Related: [[Recurrent Neural Networks]], [[LSTM]].
