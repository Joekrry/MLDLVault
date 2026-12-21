---
tags: [architectures, generative, evaluation]
status: complete
---

# Evaluating Generative Models

## Likelihood-based
Exact or bounded log-likelihood / bits per dimension (flows, autoregressive models, VAEs via ELBO or importance-weighted bound) and perplexity $\exp(\text{NLL per token})$ for language models ([[Entropy and Cross-Entropy]]). Not comparable across models with different tokenization or data discretization; high likelihood does not guarantee good samples, and low likelihood can accompany good samples (Theis et al. 2016, "A note on the evaluation of generative models"); likelihoods can favor OOD data ([[Normalizing Flows]]).

## Sample-based image metrics
- **Inception Score:** $\exp\mathbb E_x\mathrm{KL}(p(y\mid x)\Vert p(y))$ using an Inception classifier: rewards confident (quality) and diverse (marginal entropy) predictions; ignores the real data distribution, depends on ImageNet classes.
- **FID** (Heusel et al. 2017): Fréchet distance between Gaussians fit to Inception features of real and generated samples: $\lVert\mu_r-\mu_g\rVert^2+\operatorname{tr}\big(\Sigma_r+\Sigma_g-2(\Sigma_r\Sigma_g)^{1/2}\big)$ ([[Wasserstein and Optimal Transport]]). Lower is better; biased with small sample size (use 10k–50k), sensitive to feature extractor and preprocessing; Gaussian assumption; improvements in FID may not match human preference.
- **Precision and recall for distributions** (Kynkäänniemi et al. 2019): fidelity (generated samples inside real-data manifold) and diversity (real samples covered); also density/coverage.
- KID (unbiased MMD), CLIP-based scores for text-image alignment, FD-DINOv2 as a better feature space.

## Text and other
Perplexity, BLEU/ROUGE (limited), LLM-as-judge and human preference/Elo, task benchmarks; audio MOS; memorization and privacy audits via nearest-neighbor retrieval and extraction attacks.

## Human evaluation
Side-by-side preference studies remain the gold standard; need protocol design, rater agreement and statistical testing ([[Statistical Comparison of Models]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| FID improves, samples worse | Metric gaming, feature extractor limits | Human check, other features | Multiple metrics |
| FID varies across runs | Small sample size, seeds | Repeat | More samples, report variance |
| Overfitting/memorization unseen | Metrics ignore copying | Nearest-neighbor retrieval | Add novelty tests |

## Links
Related: [[Goodhart Law and Metric Gaming]], [[Generative Adversarial Networks]].
