---
tags: [architectures, gnn, spectral]
status: complete
---

# Graph Convolutional Networks

## Spectral background
Graph Fourier basis: eigenvectors $U$ of the Laplacian $L=U\Lambda U^\top$ ([[Graph Linear Algebra]]). A spectral filter $g_\theta(\Lambda)$ acts as $g_\theta(L)x=Ug_\theta(\Lambda)U^\top x$; computing it needs an eigendecomposition and is not localized. **ChebNet** (Defferrard et al. 2016) approximates $g_\theta$ by Chebyshev polynomials of order $K$: $\sum_{k=0}^{K}\theta_kT_k(\tilde L)x$, which is $K$-localized and needs no eigendecomposition.

## GCN
Kipf and Welling (2017) take $K=1$ with $\lambda_{\max}\approx2$ and tie parameters, giving the layer
$$H^{(l+1)}=\sigma\big(\hat AH^{(l)}W^{(l)}\big),\qquad\hat A=\tilde D^{-1/2}\tilde A\tilde D^{-1/2},\ \tilde A=A+I.$$
The **renormalization trick** (adding self-loops) keeps eigenvalues of $\hat A$ in $(-1,1]$ and avoids exploding/vanishing signals in deep stacks. Node update: $h_v'=\sigma\big(\sum_{u\in\mathcal N(v)\cup v}\frac1{\sqrt{\tilde d_u\tilde d_v}}W h_u\big)$: a degree-normalized average of neighbor features (message passing, [[Graph Neural Network Foundations]]). $\hat A$ acts as a low-pass filter: it smooths signals over the graph, matching homophilous graphs.

## Practice
Two layers usually best on citation benchmarks (Cora, Citeseer). Full-batch training needs $O(\lvert E\rvert d)$ per layer; transductive; scaling by sampling/clustering (Cluster-GCN) ([[GraphSAGE and GAT]]). Normalization choice, dropout and weight decay matter.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Deep GCN degrades | Over-smoothing | Feature variance across nodes | Residuals, [[Over-smoothing and Over-squashing]] fixes |
| Poor on heterophilous graphs | Low-pass filter | Edge homophily ratio | Separate ego/neighbor weights |
| Not scalable | Full-batch | Memory | Sampling/mini-batch |

## References
- Kipf and Welling (2017). Semi-supervised classification with graph convolutional networks. ICLR.
- Defferrard et al. (2016). Convolutional neural networks on graphs with fast localized spectral filtering. NeurIPS.

## Links
Related: [[Spectral Clustering]], [[Convolution Operation]].
