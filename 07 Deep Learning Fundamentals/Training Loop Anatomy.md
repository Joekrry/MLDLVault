---
tags: [deep-learning, training, practice]
status: complete
---

# Training Loop Anatomy

## One step
```python
model.train()
for x, y in loader:
    x, y = x.to(device), y.to(device)
    opt.zero_grad(set_to_none=True)
    loss = loss_fn(model(x), y)      # forward
    loss.backward()                  # gradients
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm)  # optional
    opt.step()                       # update
    sched.step()                     # per step or per epoch, by schedule
```
Order matters: gradients must be zeroed before `backward`, `opt.step()` before `sched.step()`.

## Components
| Part | Responsibility | Common mistakes |
|---|---|---|
| Data loader | Shuffle, batch, augment | No shuffling; shared RNG across workers ([[Reproducibility and Seed Variance]]) |
| Forward/loss | Compute scalar loss | Wrong loss input (probabilities vs logits) |
| Backward | Accumulate gradients | Missing zeroing; graph retained by logging |
| Gradient processing | Clip, scale (mixed precision) | Clipping before unscaling |
| Optimizer step | Apply update | Parameters missing from optimizer |
| Scheduler | Change LR | Stepped at wrong frequency ([[Learning Rate Diagnosis]]) |
| Evaluation | `model.eval()`, `no_grad` | Forgetting to switch modes back |
| Checkpointing | Save model, optimizer, scheduler, RNG, step | Saving only weights; cannot resume exactly |
| Logging | Loss, gradient norm, LR, throughput | Logging tensors that hold the graph |

## Gradient accumulation
To emulate batch size $B\cdot k$, divide each micro-batch loss by $k$, call `backward` $k$ times, then step once. Batch-dependent layers (BatchNorm) still see micro-batches.

## Checks before a long run
Overfit a tiny subset, verify the initial loss, log gradient norms, confirm resume from checkpoint reproduces the next steps ([[Training Debugging Playbook]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Eval metrics fluctuate wildly | Dropout/BN in train mode | Mode flags | `eval()` |
| Resume changes curve | Optimizer/scheduler/RNG not restored | Compare steps | Full state checkpoint |
| Throughput low | Data loading bound | Profile loader vs GPU | More workers, prefetch |
| Effective LR wrong with accumulation | Loss not divided | Scale of gradients | Divide loss by $k$ |

## Links
Related: [[Computational Graphs and Autodiff in Practice]], [[Early Stopping]].
