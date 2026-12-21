---
tags: [nlp, embeddings, representation]
status: complete
---

# Word Embeddings

## Distributional hypothesis
Words occurring in similar contexts have similar meanings. Embeddings are dense vectors $v_w\in\mathbb R^d$ ($d\sim100$–300) learned so that geometry reflects usage ([[Embeddings and Representations]]).

## word2vec
**Skip-gram:** predict context words $c$ from center $w$: maximize $\sum\ln p(c\mid w)$ with $p(c\mid w)=\frac{\exp(u_c^\top v_w)}{\sum_{c'}\exp(u_{c'}^\top v_w)}$ (separate input/output vectors). The full softmax is costly; **negative sampling** replaces it with a binary objective: $\ln\sigma(u_c^\top v_w)+\sum_{k=1}^K\mathbb E_{n\sim P_n}\ln\sigma(-u_n^\top v_w)$, with $P_n\propto\text{freq}^{3/4}$ (Mikolov et al. 2013). **CBOW** predicts the center from averaged context. Levy and Goldberg (2014): skip-gram with negative sampling implicitly factorizes a shifted pointwise mutual information matrix, $v_w^\top u_c\approx\text{PMI}(w,c)-\ln K$ ([[Mutual Information]], [[Matrix Factorizations]]).

## GloVe
(Pennington et al. 2014.) Fit $v_i^\top\tilde v_j+b_i+\tilde b_j\approx\ln X_{ij}$ with weighted least squares on the co-occurrence matrix $X$; global statistics, explicitly factorization-based.

## fastText
(Bojanowski et al. 2017.) Represent a word as the sum of its character $n$-gram vectors (plus the word), so rare, misspelled and unseen words get embeddings; strong for morphologically rich languages.

## Properties and caveats
Linear analogies ($v_{king}-v_{man}+v_{woman}\approx v_{queen}$) hold approximately and partly via nearest-neighbor search excluding the query words; embeddings encode biases of the corpus (gender, race; Bolukbasi et al. 2016) ([[Subgroup Performance Gaps]]); one vector per word cannot represent polysemy; superseded by contextual embeddings from pretrained transformers ([[Masked Language Modeling and BERT]]). Evaluate with similarity benchmarks and downstream tasks; anisotropy affects cosine.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Poor rare-word vectors | Few contexts | Frequency vs quality | fastText, subwords |
| Bias in analogies | Corpus bias | Association tests | Debiasing (limited) |
| Frequency dominates | Raw co-occurrence | Top neighbors | Subsampling, PMI |

## Links
Related: [[Text Preprocessing and Tokenization]], [[Singular Value Decomposition]].
