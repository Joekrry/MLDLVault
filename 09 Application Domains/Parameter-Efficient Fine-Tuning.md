---
tags: [nlp, fine-tuning, peft]
status: complete
---

# Parameter-Efficient Fine-Tuning

Update a small number of parameters while freezing the pretrained model, reducing optimizer memory (Adam states, [[Adam and AdamW]]) and storage per task.

## LoRA
(Hu et al. 2022.) For a frozen weight $W_0\in\mathbb R^{d\times k}$, learn a low-rank update $\Delta W=\frac\alpha rBA$ with $B\in\mathbb R^{d\times r}$ (init 0), $A\in\mathbb R^{r\times k}$ (Gaussian init), $r\ll\min(d,k)$ (typically 4–64): output $h=W_0x+\frac\alpha rBAx$. Trainable parameters $r(d+k)$ per matrix versus $dk$. Motivated by low intrinsic dimension of fine-tuning updates (Aghajanyan et al. 2021). After training, merge $W=W_0+\Delta W$: no inference latency. Applied to attention projections (and often MLP layers). Multiple LoRAs can be swapped per task. Quality close to full fine-tuning for many tasks, but can underperform on tasks needing large behavioral shifts or new knowledge ("LoRA learns less and forgets less", Biderman et al. 2024) ([[Matrices and Linear Maps]], [[Singular Value Decomposition]]).

## QLoRA
(Dettmers et al. 2023.) Quantize the frozen base model to 4-bit NormalFloat with double quantization and paged optimizers; backpropagate through it into LoRA adapters kept in higher precision: fine-tune a 65B model on a single 48 GB GPU ([[Floating Point Arithmetic]], [[Model Compression]]).

## Other methods
| Method | Idea |
|---|---|
| Adapters (Houlsby et al. 2019) | Small bottleneck MLP inserted after sublayers; adds inference latency |
| Prefix/prompt tuning | Learn continuous prompt vectors (soft prompts) prepended to inputs or each layer; competitive only at large scale |
| BitFit | Train only bias terms |
| (IA)³ | Learned scaling vectors |
| DoRA, rsLoRA, LoRA+ | Magnitude/direction decomposition, rank-stabilized scaling, different LRs for $A,B$ |

## Practice
Tune rank, $\alpha$ (scale), target modules, LR (higher than full FT, e.g. $10^{-4}$); dropout on adapters; evaluate for forgetting ([[Fine-tuning and Instruction Tuning]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Underfits new task | Rank too low, few modules | Train loss vs full FT | Higher rank, more modules |
| Unstable | LR/scale mismatch | Loss | Tune $\alpha/r$, LR |
| Merge quality loss with quantized base | Rounding after merge | Eval merged vs unmerged | Keep adapters separate |

## Links
Related: [[Hypernetworks]], [[LLM Fine-tuning Failure Modes]].
