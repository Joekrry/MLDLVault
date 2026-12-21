---
tags: [architectures, memory, neural-computation]
status: complete
---

# Memory-Augmented Networks

## Motivation
RNN hidden states have limited, entangled capacity. Add an external memory matrix $M\in\mathbb R^{N\times d}$ that a controller reads and writes with differentiable operations.

## Neural Turing Machine
(Graves et al. 2014.) A controller (LSTM or MLP) emits read/write heads. **Content addressing:** weights $w_i=\operatorname{softmax}(\beta\cdot\cos(k,M_i))$; **location addressing:** interpolation with previous weights, convolutional shift, sharpening. **Read:** $r=\sum_iw_iM_i$. **Write:** erase then add: $M_i\leftarrow M_i(1-w_ie)+w_ia$. Everything differentiable, trained end-to-end by backpropagation ([[Attention Mechanism]], [[Recurrent Neural Networks]]). Solved copy, sort and associative recall tasks, generalizing to longer sequences.

## Successors
Differentiable Neural Computer (dynamic allocation, temporal link matrix), memory networks (Weston et al.; end-to-end memory networks use attention over stored sentences), key-value memories, retrieval-augmented language models (retrieve passages from an external corpus, [[Long Context Methods]]), Transformer-XL-style segment recurrence and compressive memories, Hopfield-style memories ([[Hopfield Networks and Associative Memory]]). In effect, transformers' KV cache acts as an attention-addressed memory.

## Challenges
Hard to train (sensitive to initialization, gradient problems), sequential memory access slows parallel hardware, scaling memory size, benchmarks are synthetic; practical impact came via attention and retrieval.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Memory not used | Controller ignores reads | Read-weight entropy | Curriculum, initialization |
| Interference | Overwriting | Write-weight sharpness | Allocation mechanisms |
| Training NaNs | Unbounded memory values | Memory norms | Clipping, normalization |

## Links
Related: [[Sequence-to-Sequence Models]], [[Transformer Encoder-Decoder]].
