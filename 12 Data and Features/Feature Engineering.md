---
tags: [data, features, engineering]
status: complete
---

# Feature Engineering

Transforming raw data into inputs that expose structure to the model. Often the largest lever for classical models on tabular data; less so for deep models on raw perceptual data, which learn features ([[Inductive Bias and Occam Razor]]).

## Techniques
- **Transformations:** log/power for skew, ratios and differences (price per area, delta from baseline), polynomial and interaction terms ([[Polynomial Regression and Basis Expansion]]).
- **Binning/discretization:** equal-width, quantile or supervised bins; captures nonlinearity for linear models; loses information.
- **Aggregations:** group statistics (mean, count, std per user/entity/window), rolling and lag features for time series ([[Time Series Forecasting with ML]]), target-independent counts.
- **Domain features:** physics-based, date/time components (hour, weekday, cyclic encoding $\sin,\cos$), text statistics, geographic distances, graph features (degree, PageRank).
- **Text/image/other:** TF-IDF, embeddings from pretrained models ([[Word Embeddings]], [[Embeddings and Representations]]).
- **Categorical handling:** [[Categorical Encoding]]; **missingness features** ([[Missing Data]]).
- **Automated:** deep feature synthesis, genetic programming, learned interactions; foundation-model embeddings.

## Which models need it
Linear models/SVMs: nonlinear terms and interactions; trees: can learn thresholds and interactions but struggle with ratios/linear combinations; neural nets: learn interactions but benefit from good scaling and encodings ([[Deep Learning for Tabular Data]]).

## Rules
Build features with the prediction-time availability in mind ([[Data Leakage]]); compute within training folds when fitted; document definitions (single source for training and serving, [[Production Degradation]]); validate each feature's value by ablation ([[Ablation Studies]]); avoid exploding feature count ([[Feature Selection]], [[Sample Size and Dimensionality Heuristics]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Great CV, bad live | Feature unavailable at inference/leaky | Point-in-time features |
| Overfitting after adding features | Too many candidates | Selection, regularization |
| Train/serve skew | Different feature code | Shared library, feature store |

## Links
Related: [[Feature Scaling and Normalization]], [[Multicollinearity]].
