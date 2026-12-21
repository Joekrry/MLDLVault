---
tags: [recsys, collaborative-filtering, matrix-factorization]
aliases: [Recommender Systems]
status: complete
---

# Collaborative Filtering and Matrix Factorization

## Setting
Users $u$, items $i$, sparse interaction matrix $R$ (ratings, clicks, purchases). Predict missing entries or rank items per user using patterns across users.

## Neighborhood methods
User-based/item-based kNN with cosine or Pearson similarity: $\hat r_{ui}=\frac{\sum_{j\in N_k(i)}s_{ij}r_{uj}}{\sum\lvert s_{ij}\rvert}$ ([[k-Nearest Neighbors]]); simple, interpretable, weak under sparsity.

## Matrix factorization
$\hat r_{ui}=\mu+b_u+b_i+p_u^\top q_i$ with latent factors $p_u,q_i\in\mathbb R^k$ ([[Matrix Factorizations]], [[Singular Value Decomposition]]). Minimize $\sum_{(u,i)\in\Omega}(r_{ui}-\hat r_{ui})^2+\lambda(\lVert p_u\rVert^2+\lVert q_i\rVert^2+b^2)$ over **observed** entries only (Netflix Prize; Koren et al. 2009) by SGD or ALS (alternately solve ridge regressions for $P$ and $Q$; parallelizable; [[Ridge Regression]]). Probabilistic MF puts Gaussian priors on factors ([[Regularization as MAP Estimation]]).

## Implicit feedback
Clicks/views have no negatives: unobserved does not mean disliked. **Weighted ALS** (Hu, Koren and Volinsky 2008): binary preference $p_{ui}=\mathbb 1[r_{ui}>0]$ with confidence $c_{ui}=1+\alpha r_{ui}$, loss over all pairs weighted by $c_{ui}$. **BPR** (Rendle et al. 2009): pairwise loss $-\ln\sigma(\hat x_{ui}-\hat x_{uj})$ with sampled negatives ([[Learning to Rank]]). Neural CF and autoencoders (Mult-VAE).

## Evaluation
Rating RMSE is a weak proxy; use top-$k$ metrics (recall@$k$, NDCG; [[Ranking Metrics]]) with time-based splits. Sampled-negative metrics can mislead rank comparisons (Krichene and Rendle 2020). Also diversity, novelty, coverage, fairness ([[Bias in Recommender Feedback]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Popular items dominate | Popularity bias | Item-frequency of recommendations | Debiasing, regularization |
| Cold-start users/items | No interactions | Segment metrics | Content features ([[Cold Start and Exploration]]) |
| Overfits with large $k$ | Sparse data | Validation vs $k$ | Regularize |
| Offline gains don't transfer | Feedback loop, exposure bias | [[Offline versus Online Evaluation]] | Counterfactual methods |

## Links
Related: [[Two-Tower and Retrieval Models]], [[Association Rule Mining]].
