---
tags: [tabular, deep-learning]
status: complete
---

# Deep Learning for Tabular Data

## Models
- **MLPs with embeddings:** categorical features embedded; numerical features standardized or embedded via piecewise-linear/periodic encodings (Gorishniy et al. 2022), which improves MLPs substantially ([[Multilayer Perceptrons]]).
- **TabNet** (Arik and Pfister 2021): sequential attention selecting features per decision step; sparse masks for interpretability.
- **FT-Transformer** (Gorishniy et al. 2021): each feature tokenized into an embedding, transformer encoder with a [CLS] token; strong among deep tabular models ([[Self-Attention and Multi-Head Attention]]).
- Others: NODE (differentiable oblivious decision ensembles), SAINT (row and column attention), ResNet-style MLPs, TabPFN (a transformer pretrained on synthetic datasets for in-context prediction on small tables), retrieval-augmented tabular models (TabR).

## Why gradient-boosted trees often win
Grinsztajn et al. (2022): on medium-sized datasets tree ensembles stay state of the art with less tuning because tabular data have (1) **uninformative features** (trees ignore them, MLPs are hurt), (2) **irregular target functions** (MLPs are biased toward smooth functions; [[Neural Tangent Kernel and Lazy Training]]), and (3) **non-rotationally-invariant structure** (feature axes carry meaning, while MLPs are rotation invariant in the first layer). Also heterogeneous scales, missing values and small data ([[Gradient Boosting]], [[XGBoost LightGBM CatBoost]], [[Inductive Bias and Occam Razor]]).

## When deep models help
Very large datasets, multimodal inputs (text or images beside tables), pretraining across tables, online learning, embeddings reused elsewhere; blends of GBDT and neural nets often beat either ([[Stacking and Blending]]).

## Practice
Strong baselines first; numerical preprocessing (quantile transform, log for skewed features), target encoding with leakage care, early stopping, many hyperparameter trials, report seed variance ([[Reproducibility and Seed Variance]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| MLP worse than GBDT | Irregular targets, irrelevant features | Feature-selection ablation | Feature engineering, embeddings, trees |
| Sensitive to hyperparameters | Optimization/regularization | Variance across trials | Robust defaults, ensembling |
| Overfits small data | Capacity | Learning curve | TabPFN-style, regularization |

## Links
Related: [[Data Augmentation]], [[Tree Ensemble Failure Modes]].
