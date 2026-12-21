---
tags: [unsupervised, clustering, model-selection]
status: complete
---

# Choosing the Number of Clusters

## Methods
- **Elbow:** plot within-cluster sum of squares $W_k$ against $k$; pick the bend. Subjective; often no clear elbow, since $W_k$ always decreases.
- **Silhouette:** choose $k$ maximizing average silhouette ([[Clustering Evaluation]]).
- **Gap statistic** (Tibshirani et al. 2001): $\text{Gap}(k)=\mathbb E^*[\ln W_k]-\ln W_k$, comparing to the expectation under a null reference distribution (uniform on the data's bounding box or PCA-aligned box); choose smallest $k$ with $\text{Gap}(k)\ge\text{Gap}(k+1)-s_{k+1}$.
- **Information criteria for mixtures:** BIC $=-2\ln\hat L+p\ln n$, AIC $=-2\ln\hat L+2p$ with $p$ free parameters; pick the minimum ([[Gaussian Mixture Models and EM]], [[Minimum Description Length and Compression]]). BIC is consistent for well-specified mixtures; misspecification inflates $k$.
- **Stability:** cluster bootstrap subsamples and choose $k$ giving reproducible partitions.
- **Eigengap** for spectral clustering ([[Spectral Clustering]]); dendrogram cut height ([[Hierarchical Clustering]]); nonparametric Bayes (Dirichlet process mixtures) infers $k$.
- **Downstream validation:** choose $k$ giving best task performance or interpretability.

## Pitfalls
There may be no true $k$ (continuous structure, hierarchical clusters at several scales); different criteria disagree; criteria are tied to the algorithm's cluster shape assumptions; using the same data to choose $k$ and report cluster quality is circular.

## Links
Related: [[k-Means and k-Means++]], [[Clustering Failure Modes]].
