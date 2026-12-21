---
tags: [reference, cheatsheet, hyperparameters]
status: complete
---

# Hyperparameter Defaults Cheatsheet

Starting points, not rules. Tune on a log scale; values interact with batch size, depth, width and schedule ([[Hyperparameter Sensitivity Analysis]], [[Learning Rate Selection]]).

## Optimizers
| Setting | Typical start |
|---|---|
| SGD + momentum (CNNs) | LR 0.1 (batch 256), momentum 0.9, weight decay $5\cdot10^{-4}$–$10^{-4}$, cosine/step decay ([[Momentum and Nesterov]]) |
| Adam (small nets) | LR $10^{-3}$–$10^{-4}$, $\beta=(0.9,0.999)$, $\epsilon=10^{-8}$ ([[Adam and AdamW]]) |
| AdamW (transformers) | LR $10^{-4}$–$10^{-3}$ (smaller with width), $\beta_2=0.95$–0.999, weight decay 0.01–0.1, warmup 1–5% of steps, cosine decay, grad clip 1.0 ([[Learning Rate Schedules]]) |
| Fine-tuning pretrained | LR $10^{-5}$–$10^{-4}$, few epochs ([[Transfer Learning and Fine-tuning]]) |
| LoRA | LR $10^{-4}$–$10^{-3}$, rank 8–64, $\alpha\approx2r$ ([[Parameter-Efficient Fine-Tuning]]) |

## Regularization
Dropout 0.1–0.5 (0 for large-data pretraining); label smoothing 0.1 ([[Label Smoothing]]); weight decay as above; stochastic depth 0.1–0.4 ([[Stochastic Depth]]); mixup $\alpha\approx0.2$; early stopping patience 3–10 epochs.

## Classical models
| Model | Start |
|---|---|
| Ridge/lasso | $\lambda$ on log grid $10^{-4}$–$10^{2}$ with standardized features ([[Ridge Regression]], [[Lasso and Sparsity]]) |
| Logistic regression | $C=1$ (L2), tune log grid |
| SVM (RBF) | $C\in[10^{-2},10^{3}]$, $\gamma\in[10^{-4},10]$ log grid; standardize ([[Support Vector Machines]]) |
| $k$-NN | $k=5$–$25$, odd, scaled features |
| Random forest | 300–1000 trees, $m_{try}=\sqrt d$ (clf) or $d/3$ (reg), min leaf 1–5 ([[Random Forests]]) |
| Gradient boosting | LR 0.03–0.1, 500–5000 trees with early stopping, depth 4–8 (leaves 31–127), subsample 0.7–0.9, colsample 0.7–1 ([[Gradient Boosting]]) |
| k-means | $k$ by silhouette/stability, 10 restarts k-means++ ([[k-Means and k-Means++]]) |
| DBSCAN | MinPts $\ge d+1$, $\varepsilon$ from $k$-distance knee ([[DBSCAN and HDBSCAN]]) |
| t-SNE / UMAP | perplexity 5–50 / n_neighbors 15, min_dist 0.1 ([[t-SNE]], [[UMAP]]) |

## Deep learning specifics
Batch size 32–512 (scale LR with it); He init for ReLU, normalized residual branches ([[Weight Initialization]]); BatchNorm momentum 0.1; LayerNorm $\epsilon=10^{-5}$–$10^{-6}$; attention dropout 0–0.1; gradient clipping 0.5–1.0 ([[Gradient Clipping]]); mixed precision BF16 ([[Mixed Precision Training]]).

## RL
PPO: clip 0.2, GAE $\lambda$ 0.95, $\gamma$ 0.99, 3–10 epochs, entropy coeff 0–0.01, LR $3\cdot10^{-4}$ annealed ([[Proximal Policy Optimization]]). DQN: replay 1M, target update 1k–10k steps, $\varepsilon$ 1→0.01 ([[DQN and Extensions]]). SAC: LR $3\cdot10^{-4}$, $\tau=0.005$, auto temperature ([[DDPG TD3 and SAC]]).

## Evaluation and tuning
Validation ≥ thousands of examples for 1-point precision; ≥5 seeds for comparisons ([[Reproducibility and Seed Variance]]); tune with random search over log scales before fancier methods ([[Hyperparameter Optimization]]).

## Links
Related: [[Debugging Cheatsheet]], [[Formula Cheatsheet]].
