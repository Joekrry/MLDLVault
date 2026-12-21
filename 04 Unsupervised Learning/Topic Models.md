---
tags: [unsupervised, text, latent-variable]
status: complete
---

# Topic Models

## Latent semantic and pLSA
LSA factorizes the term-document matrix by truncated SVD ([[Singular Value Decomposition]]). **pLSA** (Hofmann 1999) is probabilistic: $p(w,d)=\sum_zp(z)p(d\mid z)p(w\mid z)$ fitted by EM ([[Gaussian Mixture Models and EM]]); it has no generative model for new documents and parameters grow with the number of documents (overfitting). Equivalent to KL-NMF ([[Nonnegative Matrix Factorization]]).

## Latent Dirichlet allocation
(Blei, Ng and Jordan 2003.) Generative process: for each topic $k$, word distribution $\phi_k\sim\text{Dir}(\beta)$. For each document $d$: topic proportions $\theta_d\sim\text{Dir}(\alpha)$; for each word position: topic $z\sim\text{Cat}(\theta_d)$, word $w\sim\text{Cat}(\phi_z)$. Dirichlet priors ([[Common Continuous Distributions]]) smooth and enable inference on new documents; small $\alpha$ gives sparse topic mixtures.

## Inference
Exact posterior is intractable. **Variational inference** (mean-field, original paper; online variational Bayes for scale, [[Variational Inference]]) and **collapsed Gibbs sampling** (integrate out $\theta,\phi$; resample $z$ with $p(z_i=k\mid\cdot)\propto(n_{dk}^{-i}+\alpha)\frac{n_{kw}^{-i}+\beta}{n_k^{-i}+V\beta}$, [[Markov Chain Monte Carlo]]).

## Practice
Choose number of topics $K$ by held-out perplexity (imperfect proxy), topic coherence (e.g. NPMI) and human inspection. Preprocess: stop words, rare words, lemmatization. Topics are not unique and can be unstable; interpretation requires care. Neural topic models and embedding-based methods (BERTopic: cluster document embeddings, [[Embeddings and Representations]]) often give more coherent topics for short texts.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Junk/stopword topics | Preprocessing | Filter vocabulary |
| Redundant or mixed topics | $K$ wrong | Tune, coherence |
| Unstable across runs | Local optima | Multiple runs, stable init |
| Poor on short texts | Sparse counts | Aggregate documents, embedding methods |

## Links
Related: [[Bayes Theorem and Conjugate Priors]], [[k-Means and k-Means++]].
