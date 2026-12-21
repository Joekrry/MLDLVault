---
tags: [data, features, encoding]
status: complete
---

# Categorical Encoding

| Encoding | Description | Best for | Risks |
|---|---|---|---|
| **One-hot** | Binary column per category | Linear/NN models, low cardinality | High dimension; sparse; unseen categories |
| **Ordinal/label** | Integer codes | Truly ordered categories; trees | Imposes false order for nominal in linear models |
| **Target (mean) encoding** | Replace category by (smoothed) mean target | High cardinality | **Target leakage** unless computed out-of-fold; overfit rare categories |
| **Count/frequency** | Category frequency | Trees, high cardinality | Collisions between categories with equal counts |
| **Hashing** | Hash category to $m$ buckets | Very high cardinality, streaming | Collisions; no inverse |
| **Binary/base-$N$** | Binary digits of code | Medium cardinality | Arbitrary groupings |
| **Embeddings** | Learned dense vectors | Deep models, very high cardinality | Needs data; unseen handling ([[Embeddings and Representations]]) |
| **Leave-one-out / CatBoost ordered** | Target stats using only previous rows | GBDT | ([[XGBoost LightGBM CatBoost]]) |

## Smoothed target encoding
$\hat\mu_c=\frac{n_c\bar y_c+m\bar y}{n_c+m}$ (shrinks toward global mean $\bar y$ with strength $m$; equivalent to a Beta/Gaussian prior, [[Bayes Theorem and Conjugate Priors]]); compute on out-of-fold data ([[Data Leakage]], [[Cross-Validation]]); add noise.

## Practical issues
Unseen categories at inference (map to "other"/unknown bucket, rare-category grouping); high-cardinality IDs memorize rows; dummy-variable trap (drop one level in unregularized linear models; [[Multicollinearity]]); consistency of category sets between train and serving ([[Production Degradation]]); hierarchical categories (zip → region).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| CV score much higher than holdout | Target-encoding leakage | Out-of-fold check | OOF encoding |
| Memory blowup | One-hot of IDs | Cardinality | Hashing, embeddings |
| Errors on new categories | Unseen levels | Category coverage | Unknown bucket |

## Links
Related: [[Feature Engineering]], [[Deep Learning for Tabular Data]].
