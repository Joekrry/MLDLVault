---
tags: [deep-learning, pruning, generalization]
status: complete
---

# Overparameterization and Lottery Ticket

## Overparameterization
Modern networks often have more parameters than training examples and can fit random labels (Zhang et al. 2017), yet generalize on real data. Classical capacity-based explanations do not account for this; implicit regularization of gradient-based training, flat minima and the double-descent phenomenon are among the studied explanations ([[Double Descent and Interpolation]], [[Bias-Variance Tradeoff]]). No single explanation is settled.

## Pruning
Trained networks can often be pruned heavily (by weight magnitude, structured filters, etc.) with little loss in accuracy (Han et al. 2015), showing many parameters are redundant after training. Pruning to save inference cost is separate from the question of why training works better with many parameters.

## Lottery ticket hypothesis
Frankle and Carbin (2019) report that dense networks contain small subnetworks ("winning tickets") that, when trained in isolation from their original initialization, match the full network's accuracy. Procedure: train, prune the smallest-magnitude weights, reset the surviving weights to their initial values, retrain; iterate. Caveats established later:
- In larger networks, tickets are found only when rewinding to an early training iterate, not iteration zero (Frankle et al. 2020).
- Random reinitialization of the pruned structure often does worse, so both structure and initialization matter in small settings; Liu et al. (2019) find that for structured pruning of large nets, training the pruned architecture from scratch can match fine-tuning, challenging the importance of inherited weights.
- Finding tickets requires training the full network, so they do not reduce training cost by themselves.

## Practical takeaway
Overparameterize for optimization and generalization, then compress for deployment ([[Model Compression]]). Sparse weights give speed only with hardware or kernels that exploit sparsity.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Pruned model collapses | Too aggressive or one-shot | Accuracy vs sparsity curve | Iterative pruning, fine-tune |
| No speedup after pruning | Unstructured sparsity | Latency measurement | Structured pruning |
| Ticket not found | Wrong rewind point | Rewind to early iterate | Rewind |

## References
- Zhang et al. (2017). Understanding deep learning requires rethinking generalization. ICLR.
- Han et al. (2015). Learning both weights and connections for efficient neural networks. NeurIPS.
- Frankle and Carbin (2019). The Lottery Ticket Hypothesis. ICLR.
- Frankle et al. (2020). Linear mode connectivity and the lottery ticket hypothesis. ICML.
- Liu et al. (2019). Rethinking the value of network pruning. ICLR.

## Links
Related: [[Capacity and Parameter Counting]], [[Capacity Probing]].
