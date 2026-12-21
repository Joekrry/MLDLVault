---
tags: [deep-learning, regularization]
status: complete
---

# Dropout and Variants

## Intuition
Randomly silencing units during training prevents units from co-adapting and acts like training an ensemble of thinned networks that share weights.

## Definition and mathematics
Inverted dropout with keep probability $q=1-p$: during training, $\tilde a=\frac{m\odot a}{q}$ with $m_i\sim\text{Bernoulli}(q)$; at test time use $a$ unchanged. Scaling by $1/q$ during training keeps $\mathbb E[\tilde a]=a$, so no test-time rescaling is needed (Srivastava et al. 2014). For a linear layer, dropout on inputs with squared loss is equivalent to adaptive L2 regularization (Wager et al. 2013), tying it to [[Regularization as MAP Estimation]].

## Variants
| Variant | What is dropped |
|---|---|
| DropConnect | Individual weights |
| Spatial dropout | Entire feature maps/channels in CNNs (adjacent pixels are correlated) |
| DropBlock | Contiguous regions of feature maps |
| Variational/recurrent dropout | Same mask across time steps in RNNs |
| Attention dropout | Attention weights in transformers |
| [[Stochastic Depth]] | Whole residual blocks |
| MC dropout | Keep dropout on at test time; average multiple stochastic passes for uncertainty (Gal and Ghahramani 2016); an approximation, not exact Bayesian inference |

## Hyperparameters
Drop rate $p$ (0.1 to 0.5; lower for convolutional and transformer layers, and often 0 in large-data pretraining), placement (after activations, before the output layer). Dropout slows convergence; more epochs may be needed.

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Eval much better than train loss | Dropout active only in training | Train loss in eval mode | Expected; compare in same mode |
| Eval worse than expected | Left in train mode, or BN interaction | `eval()` call | Fix mode |
| Underfitting | Rate too high | Validation curve ([[Validation Curves]]) | Lower rate |
| Disharmony with BatchNorm | Variance shift between train and test | Compare statistics | Place dropout after BN or reduce |

## Pitfalls
Dropout helps most in overparameterized models trained on limited data; with large datasets and short training it often hurts. MC dropout intervals tend to be miscalibrated ([[Calibration]]).

## References
- Srivastava et al. (2014). Dropout: A simple way to prevent neural networks from overfitting. JMLR.
- Gal and Ghahramani (2016). Dropout as a Bayesian approximation. ICML.
- Wager, Wang and Liang (2013). Dropout training as adaptive regularization. NeurIPS.

## Links
Related: [[Overfitting Playbook]], [[Weight Decay in Deep Networks]].
